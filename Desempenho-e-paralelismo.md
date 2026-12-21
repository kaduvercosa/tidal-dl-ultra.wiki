# Desempenho e paralelismo

Como o download paralelo funciona hoje (master) e o que limita o ganho na prática.

## Desenho atual

- **Pool com backpressure (ultra-core):** número fixo de workers consumindo fila limitada (`workers × 2`); o produtor espera com a fila cheia. Nenhuma tarefa/coroutine por faixa é criada antes da vez dela — lote de 10 mil itens não materializa 10 mil tarefas. Ordem original preservada; falha de uma faixa vira resultado de erro sem cancelar o lote; exceção fatal (sessão morta, disco cheio, Ctrl+C) cancela o restante uma vez e propaga.
- **Pipeline rede/pós (padrão com workers > 1):** a vaga de rede é liberada assim que o áudio baixa; remux/letras/tags/verificação rodam num semáforo próprio — até `workers` baixando + `workers` pós-processando. `--no-pipeline` volta à vaga da faixa inteira.
- **Gate adaptativo (`--adaptive-workers`, desligado por padrão):** começa em no máximo 2 (com pipeline, proporcional ao teto `2×workers`: começa em `workers`, p/ o ramp-up não estrangular rede+pós juntos), falha de rede corta o limite pela metade (mínimo 1), 4 downloads bons seguidos sobem 1, nunca acima do teto. Mesma regra de recuo do qobuz.
- **Segmentos DASH/HLS:** janela paralela por faixa com escritora separada e escrita em ordem (a retomada continua por contagem no DASH; no HLS, do zero). Além do teto de segmentos, há orçamento de bytes prontos esperando escrita (~32 MiB no total, mínimo 8 MiB por faixa), então a memória da janela é declarada. Automático divide um orçamento de ~16 conexões entre as faixas (mínimo 2); `--segment-workers N` fixa (1–16).
- **BTS em partes (`--download-parts`, padrão 1):** faixas de bytes paralelas por arquivo (até 4), dentro do mesmo orçamento de ~16 conexões; sem suporte a Range no servidor, volta à conexão única. Retomada por Range na conexão única.
- **Vídeo HLS:** janela paralela de segmentos com escrita em ordem (mesmo orçamento `--segment-workers` do DASH), retry por segmento, descriptografia AES-128 e escrita fora do event loop; chave buscada uma vez por URI.
- **HTTP:** um cliente httpx compartilhado, conexões dimensionadas por `max_workers` (20/10 até 32/16 de keepalive), timeout 30 s (conexão 15 s), retry com backoff em rede/5xx/429 respeitando `Retry-After`, limitador de requisições da API. Sem HTTP/2 (exigiria o extra compilado `h2`, fora do desenho a-Shell).
- **Limite de banda global:** `--limit-rate 2M` é um balde único para todos os downloads em paralelo (o limite é do programa, não de cada faixa).
- **Capa por tipo:** álbum busca a capa uma vez e reutiliza em todas as faixas; playlist agrupa por álbum (uma busca compartilhada por álbum, com as faixas dele na playlist como prova); faixa avulsa busca só a dela. Os tamanhos da capa Apple são sondados com HEADs em paralelo e só o maior que couber no teto de 16 MiB é baixado, em streaming com aborto no teto — sem baixar corpos gigantes para descartar em série. Capa do Tidal também em streaming com o mesmo teto.
- **Pré-checagem já-existe:** álbum, faixa ou playlist já no disco não buscam capa nem gênero (se faltar o `cover.jpg` com `save_cover_file`, ou com `--verify-download`, a busca continua).
- **Orçamento único:** letra, gênero, MusicBrainz e capa de playlist rodam num semáforo auxiliar próprio; o vídeo de álbum conta nas vagas de rede (HLS) e de pós (remux/tags), igual às faixas.
- **Prefetch do próximo álbum:** em lote de URLs e na discografia, os metadados do próximo álbum são buscados durante o download atual; erro vira erro daquele álbum na vez dele, sem mudar tela nem ordem.
- **Caches por sessão:** álbum, lista de faixas, capa do Tidal e capa Apple são buscados uma vez por álbum (lock por chave, sem busca duplicada em playlist paralela). Letra, gênero e MusicBrainz rodam em prefetch junto com o download da faixa e são consumidos no pós-processamento; gênero/capa/numeração da largada rodam em paralelo.
- **Executores dedicados:** escrita do download, pós-processamento (remux, probe, tags, sentinel, SQLite) e scan de biblioteca têm pools de threads próprios (tetos 8/8/4), para scan/tags não deixarem a escrita esperando. O pós de cada faixa roda num job só: probe da qualidade real → tags/capa numa gravação → `.lrc` → probe final.
- **Gravações em lote:** histórico de downloads, marcas do `sync-db`, progresso dos retroativos e o report do álbum gravam em lote/coalescidos, sem regravar o arquivo inteiro a cada faixa ou arquivo.

## O que limita na prática

- **Rede/CDN:** banda e latência do servidor mandam; paralelismo ajuda até saturar o enlace ou bater no limite da API (429 → backoff e, com o gate adaptativo, recuo).
- **Disco:** no iPhone/a-Shell, escrita e pós-processamento competem com o download; workers demais só enfileiram.
- **CPU:** descriptografia HLS, remux e tags são CPU; no a-Shell o teto é o aparelho.
- **Padrões pensados para o a-Shell:** `max_workers=3`, `download_parts=1`, gate adaptativo desligado. Subir workers em desktop com banda sobrando ajuda; no iPhone, raramente.

## Ajustes rápidos

```sh
tidal-dl dl <url> --max-workers 6          # mais faixas em paralelo (desktop)
tidal-dl dl <url> --adaptive-workers       # recua sozinho se a rede falhar
tidal-dl dl <url> --download-parts 4       # arquivo BTS único em 4 conexões
tidal-dl dl <url> --limit-rate 2M          # teto global de banda
tidal-dl dl <url> --no-pipeline            # vaga da faixa inteira (diagnóstico)
```

Mudanças de desempenho entram por fatia validada (medição offline antes/depois, suíte, CI) e são registradas no CHANGELOG; esta página é atualizada junto. Medição reproduzível: `python tools/benchmark_desempenho.py` (latência simulada — HLS 60 segmentos × 50 ms: série 3,05 s → janela 6 em 0,51 s; capa Apple 39,0 MiB → 2,0 MiB transferidos; histórico de 200 faixas 0,071 s → 0,002 s; progresso retroativo de 300 arquivos 0,109 s → 0,010 s; scan de 80 arquivos 0,408 s → 0,111 s; teto do desenho, não promessa em rede real).

## Sequencial × paralelo no terminal

- **Sequencial** (`--max-workers 1`): uma faixa por vez, com barra de
  progresso e os ramos da árvore ao vivo. Melhor para acompanhar e para
  conexões instáveis (cada faixa retoma de onde parou).
- **Paralelo** (padrão `max_workers=3`): várias faixas ao mesmo tempo,
  sem barras; cada faixa fecha num bloco único com
  `Arquivo`/`Origem`/`Letras`. O índice é o mesmo da árvore e do resumo
  nos dois modos (`[01/03]`, `[01.01]`, `[03/12]`, `[01/20]`).
- Os retroativos `tags`/`lyrics` usam o mesmo pool (máximo efetivo 3).
- `--progress-json` emite o progresso em JSON (uma linha por evento),
  para scripts.

> Estado: o desenho acima está na `master` (PR #109, PR #113 e anteriores da
> seção `[Unreleased]`), ainda não publicado no PyPI (0.5.8.5). Medição
> em rede real/conta real e no iPhone continua pendente — os números do
> benchmark são teto com latência simulada.

A capa é buscada/baixada uma vez por álbum e reutilizada em todas as faixas; em playlist, uma vez por álbum agrupado. A tela avisa esse reuso uma única vez, sem repetir o rótulo da capa em cada faixa. Faixa avulsa mantém o rótulo da própria capa.

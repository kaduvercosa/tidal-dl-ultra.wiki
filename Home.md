# tidal-dl-ultra

Downloader de terminal para o Tidal (Lossless/Hi-Res, vídeo musical e
`[ATMOS]` quando a conta/entrega traz esse conteúdo), irmão do
qobuz-dl-ultra, sobre o núcleo compartilhado **ultra-core**. Núcleo 100%
Python puro: instala e roda no a-Shell (iPhone/iPad), Termux, Windows,
macOS e Linux, sem compilar nada e sem ffmpeg obrigatório.

- Comandos: `tidal-dl` e `tdl` (o mesmo programa); no a-Shell também vale
  `python3 -m tidal_dl`.
- Tela inicial (sem argumentos, terminal interativo): logo em
  `accent_color`, só `v{versão}` em cinza, centralizado logo abaixo do
  logo, e painéis de sessão/comandos/primeiros passos. Sem `config.ini`,
  um comando de download abre o assistente de primeira configuração.
- Qualidade mostrada é sempre a **real do conteúdo entregue** (cabeçalho,
  árvore, resumo, tags e nome da pasta, ex.: `[FLAC 24／96]` no disco),
  nunca o teto do nível configurado. Álbum/playlist com qualidades mistas
  mostram o agregado real. Ver [[Qualidade-e-vídeo]].
- Regra das tags e do resumo: valor existente nunca é apagado com vazio;
  só é substituído por valor novo.
- Somente streams de áudio sem criptografia: stream protegido tenta a
  qualidade abaixo; não há descriptografia de áudio no projeto. Vídeo HLS
  com AES-128 é o mecanismo padrão do formato (chave no manifesto), não DRM.

## Estado: master × PyPI (honesto)

- **PyPI: 0.5.11** (2026-12-22; release `v0.5.11`), que pede
  `ultra-core>=0.9.1,<0.10` (o ultra-core atual do PyPI é a **0.9.4**).
  É a versão publicada atual: reúne o que estava na master depois da
  0.5.9/0.5.10, incluindo cross-platform Windows/macOS/Termux,
  `--so-videos`/`--sem-videos` com vídeo TS sempre em MP4 sem ffmpeg,
  login com QR (`segno`) em tela larga, tradução automática de letras
  opt-in (desligada por padrão), capa animada/canvas opt-in
  (`animated_cover=false`), pasta só com o artista principal (com
  `organize` retroativo reorganizando os existentes), capa reutilizada
  com aviso único, COMMENT destrinchado com links dentro do painel,
  qualidade real do conteúdo e Python 3.10–3.15.
- **`master` declara 0.5.11, mas já tem código novo não lançado**
  (conferido em 2026-12-24, head `2d00d49`; quem instala do PyPI
  continua na 0.5.11 acima): **fila única compartilhada**
  `udl`/Qobuz/Tidal com `tidal-dl adicionar`, `retry` baixando só o
  que faltou/falhou e Atalho em telas de até 32 caracteres
  ([[Fila-única]]); **login deslogado com menu servidor no navegador
  ou QR em qualquer perfil** (`login --navegador`/`--qr`); **tags
  retroativas agrupadas por álbum com gênero posto**
  ([[Tags-retroativas]]); **COMMENT com categorias e endereço
  fixo**; `organize` levando relacionados e removendo pasta vazia;
  desempenho dos outros modos; `inspect` degradando com numpy
  incompatível; nome do conteúdo por qualquer porta; **aviso de
  demora** (nenhuma espera possível fica muda: linha viva aos 5 s,
  espera conhecida de 4 s ou mais avisa de imediato, linha permanente
  `[!]` aos 30 s e depois no máximo uma por minuto, com operação,
  serviço/item, tempo, tentativa e motivo, nunca token nem URL com
  query; `TIDAL_DL_DEMORA=off|quiet|json` desliga/ajusta); **Atalho
  devolvendo só o resumo total da fila em texto puro** (sem barra,
  log, caixa, ANSI ou aviso intermediário — aviso relevante vai
  dobrado no resumo; durante a execução só o banner do Long Command
  avisa); e, no CI, **Ruff unificado** num só `ruff.yml`
  (conferir/corrigir), `actions/checkout@v7`, labels do Dependabot
  (`dependencies`, `github-actions`, `python`) e isolamento do vigia
  de demora entre testes; **faixa avulsa direta nomeada no resumo**
  e vídeo contado uma vez como vídeo (PR #162); **vídeo direto na
  pasta do álbum quando conhecido, senão por artista** (PR #163);
  e pre-commit/piso do Ruff alinhados ao CI (v0.17.8, PR #164).
  Não confunda
  "está na master" com "está no PyPI". Para usar a master, instale
  editável (ver [[Instalação]]).
- Pendências honestas: o rótulo DESTINO ainda precisa do ajuste visual
  para mostrar a pasta base; validação contra conta real e no
  iPhone/a-Shell (e em Windows/macOS/Termux reais, hoje provados nos
  runners do CI) continua pendente; e a capa animada ainda não foi
  validada em álbum real com `videoCover`. O `--so-videos` foi
  confirmado no aparelho: baixou só os vídeos, em MP4.

## Páginas

- [[Instalação]] — por dispositivo (a-Shell, Termux, Windows, macOS,
  Linux, Docker, editável), extras e atualização
- [[Login]] — PKCE (Lossless/Hi-Res) × device/QR (só AAC 320), menu
  servidor × QR deslogado (master), token,
  assistente inicial e primeiro download
- [[Comandos]] — todos os subcomandos, aliases, flags globais e
  específicas, códigos de saída
- [[Configuração]] — `config.ini`, chaves, precedência, formatos de
  nomes, perfis e ambiente
- [[Qualidade-e-vídeo]] — qualidade real, níveis `-q`, remux, filtros,
  vídeo HLS e Atmos
- [[Armazenamento-e-falhas-de-escrita]] — destino, fallback por runtime,
  staging e falhas locais de escrita
- [[Biblioteca]] — catálogo local, scan, favoritos, duplicatas, revisão
  e organização
- [[Sincronização-e-backups]] — playlists, favoritos, iCloud e cópias
  manuais (sem sincronização automática de nuvem)
- [[Letras]] — fontes, sincronia, tradução, retroativo e `watch`
- [[Tags-e-capas]] — tags, ReplayGain, capa Apple HQ e arquivos
  auxiliares
- [[Inspect]] — painéis, COMMENT destrinchado, links segmentados
- [[Desempenho-e-paralelismo]] — workers, pipeline, segmentos, banda
- [[Fila-única]] — fila única `udl`/Qobuz/Tidal, `adicionar`, `retry`
  e Atalho em 32 caracteres (master, ainda não lançado)
- [[Tags-retroativas]] — `tags` agrupado por álbum, gênero posto e
  COMMENT com endereço fixo (master, ainda não lançado)
- [[Atalho-iOS-e-perfis]] — Atalho do iOS (só o resumo total da fila em texto puro), fila e `--perfil`
- [[Hooks-e-eventos]] — eventos, webhook, ntfy, rescan e segredos
- [[Orquestrador-udl]] — comando único dos programas ultra
- [[Canary]] — vigia da API sem conta
- [[Python]] — compatibilidade 3.10–3.15
- [[Limitações-e-suporte]] — limites, estado de validação e como
  reportar problemas
- [[Solução-de-problemas]] — diagnóstico e falhas comuns
- [[Cross-platform]] — Windows, macOS, Linux, iOS/a-Shell e Termux:
  pastas nativas e diferenças por sistema
- [[Desenvolvimento]] — testes, Ruff unificado, CI (checkout v7,
  labels do Dependabot), organização do código e API v2 experimental

Projetos relacionados:
[qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra) (compartilha
formatos locais e o catálogo) e
[ultra-core](https://github.com/kaduvercosa/ultra-core) (tags, letras,
nomes e interface comuns).

Fonte de verdade do código:
[README](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/README.md),
[CHANGELOG](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/CHANGELOG.md)
e `docs/` do repositório. Esta wiki resume e organiza; em divergência,
vale o repositório. Projeto independente, sem afiliação com o Tidal; use
com a sua própria assinatura, para uso pessoal. Licença GPL-3.0.

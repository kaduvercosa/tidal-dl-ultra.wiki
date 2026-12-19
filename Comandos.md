# Comandos

Cada comando tem ajuda própria: `tidal-dl <comando> -h`. A tela inicial, também mostrada por `tidal-dl` sem argumentos, lista os comandos. Consulte [[Download e qualidade]] para flags de mídia, [[Configuração]] para chaves persistentes e [[Armazenamento e falhas de escrita]] para seleção de destino e erros locais.

## Download e busca

| Comando | Uso |
|---|---|
| `dl <URL ou .txt>` | Baixa álbum, faixa, playlist, artista ou vídeo; arquivo de texto aceita uma URL por linha. `--eps` inclui EPs/singles na discografia. |
| `search [termo]` | Busca álbuns por padrão; `-t album|track|artist|playlist` escolhe tipo. Sem termo abre modo interativo. |
| `interactive` (`i`, `fun`) | Pesquisa/explora favoritos e seleciona itens na interface. |
| `lucky <termo>` | Baixa os primeiros resultados; `-t` escolhe tipo e `-n` quantidade (1–100). |
| `retry [PASTA]` | Retoma faixas pendentes registradas por sentinelas de álbum. |
| `fila` | Gerencia links pendentes; `fila baixar` os processa, ou use `dl [opções] @fila`. |
| `import-playlist <arquivo ou URL>` | Casa faixas de arquivos ou links públicos suportados e baixa numa pasta local. |
| `export-playlist <URL> --output ARQUIVO` | Salva manifesto JSON portátil, sem mídia nem credenciais. |
| `sync-playlist <URL>` (`sp`) | Compara playlist Tidal e pasta local, baixando ausentes e movendo removidas para `_removidas/`. |
| `sync-favorites` (`sf`) | Sincroniza favoritos com o catálogo local; download é opcional. |

Na interface de busca, `--layout auto|cartao|compacto|tabela` escolhe a apresentação. `c` alterna o modo compacto; `o` muda a ordenação entre relevância, data, título, artista e qualidade. `n` inicia busca nova, `m` abre o menu e `b` abre o artista. A caixa de busca mantém histórico pelas setas ↑/↓.

`--api-v2-download` é um opt-in experimental de `dl` para uma única faixa e requer acesso TIDAL `THIRD_PARTY`; o download padrão continua na API v1. Veja [[Desenvolvimento]].

## Biblioteca e manutenção

| Comando | O que faz |
|---|---|
| `tags [PASTA]` | Atualiza tags/capas retroativamente. |
| `lyrics [PASTA]` | Busca letras para arquivos locais. |
| `inspect [ARQUIVO_OU_PASTA]` | Inspeciona tags, capa, letra e qualidade; inclui opções de auditoria/comparação. |
| `duplicates [PASTA]` | Lista duplicatas; `--mover` move excedentes para `_duplicatas/`, sem apagar. |
| `--find-duplicates [PASTA]` | Opção global que tenta agrupar por fingerprint Chromaprint; extra e `fpcalc` opcionais. |
| `cleanup [PASTA]` | Simula limpeza de temporários/pastas vazias; `--apagar` aplica. |
| `organize [PASTA]` | Reaplica formatos locais; use `--dry-run` e `--undo`. |
| `scan`, `library`, `sync-db`, `artists`, `watch` | Catálogo, correspondência de pastas, restauração de IDs, revisão de artistas e letras automáticas. Veja [[Biblioteca]]. |
| `stats` | Estatísticas; `--artistas` lista artistas e `--json` gera JSON. |

`doctor` faz diagnóstico. `login`, `logout` e `user` gerenciam/consultam sessão. `config`/`cfg` oferecem `show`, `path`, `get`, `set`, `completar`, `preferencias`, `reset` e `perfis`. `update`/`upgrade` consulta o PyPI; `completion bash|zsh|fish` imprime script de autocompletar.

## Opções globais

`--perfil NOME` (`--profile`) seleciona conta/configuração isolada. `--quiet`, `-v`, `--no-color`, `--ui auto|compact|comfortable`, `--layout auto|cartao|compacto|tabela`, `--log-level` e `--proxy URL` são opções globais e podem aparecer antes ou depois do subcomando. `-r` abre o assistente de configuração; `-p` apaga somente o banco `tidal_dl.db`; `-sc` mostra a configuração.

## Opções comuns de download

| Grupo | Opções principais |
|---|---|
| Qualidade | `-q 0..4`, `--no-fallback`, `--remux auto|python|ffmpeg|none`, `--video-quality low|medium|high` |
| Destino e nomes | `-d`, `--video-directory`, `-ff`, `-tf`, `--no-sentinel` |
| Execução | `--max-workers` (`--concurrency`), `--delay`, `--segment-workers`, `--download-parts`, `--no-pipeline`, `--adaptive-workers`, `--limit-rate` |
| Controle | `--dry-run`, `--no-db`, `--no-progress`, `--progress-json`, `--verify-download`, `--check-storage`/`--no-check-storage` |
| Seleção | `--since`, `--before`, `-b/--blacklist`, `--albums-only`, `--filter-label`, `--smart-discography`, `--playlist-as-albums`, `--no-m3u` |
| Multi-disco | `--multiple-disc-prefix`, `--multiple-disc-one-dir`, `--multiple-disc-track-format`, `--continuous-track-numbers` |
| Letras/capa | `--no-lyrics`, `--no-lyrics-fallback`, `--provedor`, `--lyrics-word-sync`, `--no-lrc-files`, `--no-embed-lyrics`, `-e`, `--embedded-art-size`, `--saved-art-size`, `--no-cover`, `--og-cover` |
| Tags e material auxiliar | `--no-album-artist-tag`, `--no-album-title-tag`, `--no-track-artist-tag`, `--no-track-title-tag`, `--no-release-date-tag`, `--no-media-type-tag`, `--no-release-type-tag`, `--no-genre-tag`, `--no-track-number-tag`, `--no-track-total-tag`, `--no-disc-number-tag`, `--no-disc-total-tag`, `--no-composer-tag`, `--no-conductor-tag`, `--no-ensemble-tag`, `--no-work-tag`, `--no-credits-tag`, `--no-replaygain-tag`, `--no-album-url-tag`, `--no-explicit-tag`, `--no-copyright-tag`, `--no-label-tag`, `--no-upc-tag`, `--no-isrc-tag`, `--no-link-tags`, `--multi-tags`, `--musicbrainz`, `--no-credits`/`--with-credits` |
| Integrações | `--events`, `--on-complete`, `--on-error`, `--on-finish`, `--webhook`, `--ntfy`, `--rescan` |

Veja [[Download e qualidade]], [[Letras]], [[Tags e capas]] e [[Hooks e eventos]] para semântica e requisitos. Cada ajuda gerada pela CLI é a fonte atualizada de valores aceitos e argumentos específicos.

## Códigos de saída

`0` indica sucesso; `1` indica falha operacional; `2` indica uso/configuração inválidos; `130` indica Ctrl+C. Em lote, um item com falha não necessariamente impede os próximos. `--atalho` tem exceção deliberada: depois de rodar e concluir, `dl --atalho` pode sair com 0 mesmo com itens falhos, pois o resumo informa os resultados. `update --check` retorna `10` quando há versão nova. Para Atalho e fila, veja [[iOS e a-Shell]].

## Opções específicas por comando

| Comando | Controles adicionais |
|---|---|
| `dl` | `--tag-only` reaplica tags ao que já existe, sem baixar; `--eps`, `-b/--blacklist`, `--since`, `--before`; `--atalho` e `--atalho-json` para Execute Long Command; `--api-v2-download` experimental, faixa única. `--dry-run` não baixa nem grava e não dispara hooks. |
| `search`, `interactive` | `-l/--limit` (paginação em blocos, máximo 500), `-sd/--sort-date`, `-sq/--skip-quality`; `search -t album|track|artist|playlist`. Sem termo em `search`, abre modo interativo. |
| `lucky` | `-t/--type album|track|artist|playlist`, `-n/--number` (1–100). |
| `sync-favorites` | `--download-new`, `--download-missing`, `--limit`, `--every MIN` (modo contínuo em primeiro plano), `--dry-run`, `-y/--yes`. |
| `import-playlist` (`ip`) | `-n/--name`, `--auto` aceita automaticamente correspondências duvidosas (limiar atual >=60%), `--dry-run`. Não apaga mídia existente. |
| `export-playlist` | `-o/--output` é obrigatório; `--force` sobrescreve arquivo JSON de saída existente. |
| `scan` (`library-scan`) | `--dry-run`, `--no-sentinel`, `--no-adopt`, `--no-review`, `--rescan`, `--max-depth`, `--fuzzy-threshold`, `--json ARQUIVO`. |
| `library` (`lib`) | ações `status`, `missing`, `list`, `history`, `review`, `reconcile`, `reset-stuck`, `unmark`; `--limit`, `--fix`, `--dry-run`, `--json`, `--report`, `--duplicates`, `--catalog`. `--fix` altera catálogo. |
| `artists` (`artist-review`) | `--modo alfabetica|sorteio`, `--sem-sincronizar`, `--json`, `--sincronizar-checklist [ARQUIVO]`, `--espelhar`, `--atualizar-seguidos` (último exige login). |
| `lyrics` | `--force`, `--dry-run`, `--limit`, `--resume` ou `--incremental`, `--undo [ID]`, `--undo-list`, `--undo-force`, `--no-undo`, `--refazer-pausas`, `--watch`. |
| `tags` | `--offline`, `--dry-run`, `--calcular-replaygain`, `--replaygain-tolerante`, `--limit`, `--tags-only`, `--covers-only`, `--both`, `--force-covers`, `--suggest-names`, `--report [ARQUIVO]` e controles retroativos listados acima. `--force-covers` pode trocar por outra edição validada; use com cautela. |
| `organize` (`rename`) | `--show-files` com `--dry-run`, `--include-playlists`, `--no-undo`, `--undo [ID]`, `--undo-list`; sem `--no-undo`, journal guarda movimentos para reversão. |
| `duplicates` (`dups`) | opções mutuamente exclusivas `--mover`, `--desfazer`, `--historico`, `--versoes`; além de `--por-isrc`, `--json`. |
| `cleanup` (`clean`) | `--apagar` aplica exclusão; `--idade HORAS` muda idade mínima dos temporários (padrão 24 h). |
| `doctor` (`check`) | `--json`; `--fix` pode aplicar chmod 600 em config/token e criar pasta de downloads ausente, sem outras correções. |
| `fila` | ações `adicionar`, `listar`, `nome`, `repetir`, `limpar`, `baixar`; só `baixar` aceita opções de rede. Qualidade e pasta entram como `dl [opções] @fila`. |
| `config` (`cfg`) | `show`, `path`, `get`, `set`, `completar`, `reset`, `perfis`, `preferencias`; `set --nova` cria chave fora da tabela; `reset -y` pula confirmação. |
| `update` (`upgrade`) | `--check` só consulta (código 10 se houver versão); `-y/--yes`; `--json`. |
| `watch` / `sync-db` | aceitam pasta opcional; como opções globais, `--watch [PASTA]` observa novos arquivos e `--sync-db [PASTA]` restaura IDs no banco. |

Aliases adicionais: `user` também é `me`, `auth`, `account`, `profile` e `info`; `doctor` também é `check`; `sync-favorites` também é `sf`; `sync-playlist` também é `sp`; `import-playlist` também é `ip`; `interactive` também é `i`/`fun`; `duplicates` também é `dups`; `organize` também é `rename`; `cleanup` também é `clean`; `update` também é `upgrade`; `config` também é `cfg`.

`-r/--reset` reabre o assistente de configuração e pode regravar `config.ini`; confirme antes se há ajustes que deseja preservar. `-p/--purge` apaga apenas `tidal_dl.db`, não a mídia nem `library.db`. A referência acima resume opções; `tidal-dl <comando> --help` é a fonte final para a versão instalada.

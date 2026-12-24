# Comandos

`tidal-dl` e `tdl` são o mesmo programa; `python3 -m tidal_dl` idem.
Sem argumentos em terminal interativo: tela inicial (logo em
`accent_color`, `v{versão}` em cinza logo abaixo) ou o assistente, se
ainda não há config. URL solta também funciona: `tidal-dl <url-do-tidal>`.
Detalhe de cada flag: `tidal-dl <comando> --help`.

## Sessão e download

| Comando | O que faz |
|---|---|
| `login` / `login --navegador` / `login --qr` (`--device`) | deslogado: menu servidor no navegador (PKCE, Lossless/Hi-Res) × QR/dispositivo (só AAC 320), em qualquer perfil (master, não lançado; na 0.5.11, `login` = PKCE colando a URL) — [[Login]] |
| `logout` / `user` | apaga o token local / conta, país, plano, qualidade máxima (`--json`) |
| `dl URL...` | faixa, álbum, playlist (+`.m3u8`), artista/discografia (`--eps`), vídeo; aceita arquivo `lista.txt` (uma URL por linha) e `@fila` |
| `search [termo]` | busca paginada (`-t album\|track\|artist\|playlist`, `-l N` até 500); sem termo abre o interativo |
| `interactive` (aliases `i`, `fun`) | seletor interativo completo (tabela/cartões, espaço marca, `c` compacto, `o` ordena, `n` nova pesquisa) |
| `lucky -t album -n 3 termo` | baixa direto os primeiros resultados (`-n` 1–100) |
| `retry [PASTA]` | sem pasta: baixa de novo só o que faltou/falhou da fila única (master, não lançado; `--simular`, `retry N`); com pasta: repete só as faixas pendentes das pastas `[INCOMPLETE]` — [[Fila-única]] |
| `adicionar LINK...` (`add`) | atalho exato de `fila adicionar` na fila única compartilhada, confirma com o nome (master, não lançado) — [[Fila-única]] |
| `sync-favorites` | diff de favoritos × catálogo; `--download-new`, `--download-missing --limit N -y`, `--every 60` (contínuo/NAS) |

Qualidades do download (`-q`): `0` AAC 96 · `1` AAC 320 · `2` FLAC
16-bit/44,1 kHz · `3` Hi-Res legado · `4` Hi-Res Lossless (FLAC 24-bit,
taxa por faixa). Ver [[Qualidade-e-vídeo]].

Flags de desempenho: `--max-workers`/`--concurrency`,
`--adaptive-workers`, `--no-pipeline`, `--segment-workers`,
`--download-parts`, `--limit-rate`, `--delay` — ver
[[Desempenho-e-paralelismo]]. Outras úteis: `-d PASTA`,
`--video-directory`, `--video-quality low|medium|high`, `--so-videos`
(só os vídeos do álbum/playlist/artista, ignora as músicas e não toca a
pasta/sentinela de áudio; não existe no `sync-favorites`),
`--sem-videos` (só as músicas), `--abrir-pasta` (abre o destino ao
terminar; iOS avisa sem rota), `--notificar`, `--dry-run`
(lista sem gravar nada, nem hooks), `--tag-only`, `--no-db`,
`--no-lyrics`/`--no-lyrics-fallback`, `--no-cover`/`--og-cover`,
`--musicbrainz`, `--remux auto|python|ffmpeg|none`, `--since`/`--before`,
`-b blacklist.txt`, `--filter-label`, `--progress-json`.

## Playlists

| Comando | O que faz |
|---|---|
| `sync-playlist URL` (alias `sp`) | pasta ⇄ playlist: baixa o que falta, move o que saiu para `_removidas/` (nada é apagado; `-y` não pergunta), reescreve o `.m3u8` |
| `import-playlist ARQUIVO\|URL` (alias `ip`) | TXT/CSV/JSON exportados (incl. manifesto `ultra-playlist` do qobuz, matching por ISRC exato) ou link público ListenBrainz/Deezer/Tidal; `-n NOME`, `--auto`, `--dry-run` |
| `export-playlist URL --output mix.ultra.json` | manifesto JSON `ultra-playlist` (título/artista/álbum/ISRC, sem áudio nem credenciais); não sobrescreve sem `--force` |

Criar playlist na conta TIDAL não está disponível: o cliente da API só lê
playlists/favoritos — o destino é sempre a pasta local `Playlist/<nome>`.

## Biblioteca local e retroativos

| Comando | O que faz |
|---|---|
| `scan PASTA` | casa pastas do disco com o catálogo (offline; `--dry-run`, `--json`) |
| `library [missing\|history\|review\|reconcile\|reset-stuck\|unmark ID]` | status do `library.db`, favoritos não baixados, revisão local, sentinelas ⇄ catálogo |
| `organize [PASTA]` | reaplica os formatos locais (`--dry-run`, `--undo`) |
| `cleanup [PASTA]` | temporários abandonados e pastas vazias (simula por padrão; `--apagar`) |
| `duplicates [PASTA]` | repetidas (`--por-isrc`, `--mover`/`--desfazer`, `--versoes`, `--historico`); nunca apaga |
| `--find-duplicates [PASTA]` | idem por fingerprint Chromaprint (extra `duplicates` + `fpcalc`; sem eles degrada com aviso) |
| `lyrics [DIR]` | letras retroativas sem baixar o áudio (`--dry-run`, `--resume`, `--undo`, `--force`, `--refazer-pausas`) |
| `tags [DIR]` | tags/capas retroativas (`--tags-only`, `--covers-only`, `--multi-tags`, `--calcular-replaygain`, `--offline`, `--dry-run`, `--undo`); na master, agrupado por álbum com gênero posto e COMMENT com endereço fixo — [[Tags-retroativas]]; nunca apaga valor com vazio |
| `inspect [ARQUIVO_OU_PASTA]` | inspetor completo — [[Inspect]] |
| `stats` | estatísticas do que você baixou (`--artistas`, `--json`) |
| `artists` (alias `artist-review`) | artistas seguidos e lançamentos pendentes (`--modo sorteio`, checklist) |
| `sync-db [PASTA]` | restaura no banco os IDs das tags da pasta |
| `watch [PASTA]` | observa a pasta e injeta letras em arquivos novos (Ctrl+C para) |

## Config, fila e sistema

| Comando | O que faz |
|---|---|
| `config` / `config show` (alias `cfg`, atalho `-sc`) | mostra a configuração em painel (`--json` redige segredos) |
| `config path` / `config get CHAVE` / `config set CHAVE VALOR` | caminho do `config.ini` / lê / grava validando (painel `OPÇÃO ALTERADA`) |
| `config completar` / `config preferencias` / `config reset` (`-r`) / `config perfis` | completa chaves que faltam / menu guiado / assistente de novo / perfis de conta |
| `fila adicionar\|listar\|nome\|repetir\|retry\|limpar\|remover\|baixar` | fila única compartilhada `udl`/Qobuz/Tidal (master, não lançado) — [[Fila-única]]; na 0.5.11, fila por programa/perfil — [[Atalho-iOS-e-perfis]] |
| `doctor [--json] [--completo]` | diagnóstico do ambiente/config/login (somente leitura, sem segredos); `--completo` soma dispositivo, pastas nativas, terminal e fila |
| `config backup` / `config exportar` | cópia/exportação do config sem segredos (nunca sobrescreve) |
| `completion bash\|zsh\|fish\|powershell` | script de autocompletar do shell |
| `update [--check] [-y]` | confere o PyPI e atualiza (manual; sem checagem em segundo plano) |
| `-p` | apaga o banco de downloads já feitos (`tidal_dl.db`), sem mexer nos arquivos |

## Flags globais, perfis e códigos de saída

- Globais valem antes **e depois** do subcomando: `--quiet`,
  `-v`/`--verbose`, `--no-color`, `--ui auto|compact|comfortable`,
  `--layout auto|cartao|compacto|tabela`, `--log-level`, `--proxy URL`.
- `--perfil NOME` separa contas/configs; `--atalho` é o modo Atalho do
  iOS (banner, anel de progresso, fila) — [[Atalho-iOS-e-perfis]].
- Hooks pós-download nos comandos que baixam: `--webhook URL`,
  `--ntfy TOPICO`, `--rescan plex,jellyfin`, `--events ARQUIVO|-`,
  `--on-complete`/`--on-error`/`--on-finish COMANDO` (detalhes em
  `docs/EVENTOS_E_HOOKS.md` do repositório).
- Códigos de saída: `0` deu certo · `1` algo falhou (inclusive playlist
  vazia e cancelamento) · `2` uso/config inválidos · `130` Ctrl+C. Um
  item que quebra no meio do lote conta como falha dele e os próximos
  continuam.

## Busca interativa, opções específicas e aliases

Na interface de busca, `--layout auto|cartao|compacto|tabela` escolhe a
apresentação. `c` alterna o modo compacto; `o` muda a ordenação entre
relevância, data, título, artista e qualidade; `n` inicia busca nova,
`m` abre o menu e `b` abre o artista. A caixa de busca mantém histórico
pelas setas ↑/↓.

| Comando | Controles adicionais |
|---|---|
| `dl` | `--tag-only` reaplica tags ao que já existe, sem baixar; `--eps`, `-b/--blacklist`, `--since`, `--before`; `--atalho`/`--atalho-json`; `--api-v2-download` experimental, faixa única ([[Desenvolvimento]]). `--dry-run` não baixa, não grava e não dispara hooks. |
| `search`, `interactive` | `-l/--limit` (paginação em blocos, máximo 500), `-sd/--sort-date`, `-sq/--skip-quality`; `search -t album\|track\|artist\|playlist`. Sem termo em `search`, abre o modo interativo. |
| `lucky` | `-t/--type album\|track\|artist\|playlist`, `-n/--number` (1–100). |
| `sync-favorites` | `--download-new`, `--download-missing`, `--limit`, `--every MIN` (contínuo em primeiro plano), `--dry-run`, `-y/--yes`. |
| `import-playlist` (`ip`) | `-n/--name`, `--auto` (limiar atual >=60%), `--dry-run`. Não apaga mídia existente. |
| `export-playlist` | `-o/--output` obrigatório; `--force` sobrescreve o JSON de saída. |
| `scan` (`library-scan`) | `--dry-run`, `--no-sentinel`, `--no-adopt`, `--no-review`, `--rescan`, `--max-depth`, `--fuzzy-threshold`, `--json ARQUIVO`. |
| `library` (`lib`) | ações `status`, `missing`, `list`, `history`, `review`, `reconcile`, `reset-stuck`, `unmark`; `--limit`, `--fix`, `--dry-run`, `--json`, `--report`, `--duplicates`, `--catalog`. `--fix` altera o catálogo. |
| `artists` (`artist-review`) | `--modo alfabetica\|sorteio`, `--sem-sincronizar`, `--json`, `--sincronizar-checklist [ARQUIVO]`, `--espelhar`, `--atualizar-seguidos` (exige login). |
| `lyrics` | `--force`, `--dry-run`, `--limit`, `--resume`/`--incremental`, `--undo [ID]`, `--undo-list`, `--undo-force`, `--no-undo`, `--refazer-pausas`, `--watch` — ver [[Letras]]. |
| `tags` | `--offline`, `--dry-run`, `--calcular-replaygain`, `--replaygain-tolerante`, `--limit`, `--tags-only`, `--covers-only`, `--both`, `--force-covers`, `--suggest-names`, `--report [ARQUIVO]` — ver [[Tags-e-capas]]. |
| `organize` (`rename`) | `--show-files` com `--dry-run`, `--include-playlists`, `--no-undo`, `--undo [ID]`, `--undo-list`; sem `--no-undo`, o journal guarda os movimentos. |
| `duplicates` (`dups`) | opções mutuamente exclusivas `--mover`, `--desfazer`, `--historico`, `--versoes`; além de `--por-isrc`, `--json`. |
| `cleanup` (`clean`) | `--apagar` aplica a exclusão; `--idade HORAS` muda a idade mínima dos temporários (padrão 24 h). |
| `doctor` (`check`) | `--json`; `--fix` pode aplicar chmod 600 em config/token e criar a pasta de downloads ausente, sem outras correções. |
| `fila` | ações `adicionar`, `listar`, `nome`, `repetir`, `limpar`, `baixar`; só `baixar` aceita opções de rede. Qualidade e pasta entram como `dl [opções] @fila`. |
| `config` (`cfg`) | `show`, `path`, `get`, `set`, `completar`, `reset`, `perfis`, `preferencias`; `set --nova` cria chave fora da tabela; `reset -y` pula a confirmação. |
| `update` (`upgrade`) | `--check` só consulta (código 10 se houver versão nova); `-y/--yes`; `--json`. |
| `watch` / `sync-db` | aceitam pasta opcional; como opções globais, `--watch [PASTA]` observa arquivos novos e `--sync-db [PASTA]` restaura IDs no banco. |

Aliases adicionais: `user` também é `me`, `auth`, `account`, `profile` e
`info`; `sync-favorites` também é `sf`; `sync-playlist` também é `sp`.
`-r/--reset` reabre o assistente e pode regravar o `config.ini`; confirme
antes se há ajustes a preservar. `-p/--purge` apaga apenas `tidal_dl.db`,
não a mídia nem o `library.db`. Hooks e eventos estão em
[[Hooks-e-eventos]]; biblioteca e sincronização, em [[Biblioteca]] e
[[Sincronização-e-backups]]. `tidal-dl <comando> --help` é a fonte final
para a versão instalada.

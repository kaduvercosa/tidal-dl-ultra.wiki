# Comandos

Cada comando tem ajuda própria: `tidal-dl <comando> -h`. A tela inicial (`tidal-dl` sem argumentos) lista tudo.

## Baixar

| Comando | O que faz |
|---|---|
| `dl <URL ou arquivo>` | álbum, faixa, playlist, artista, vídeo ou lista de URLs |
| `search <termo>` | busca de álbuns; `-t` muda o tipo (`album`, `track`, `artist` ou `playlist`) |
| `interactive` (aliases `i`, `fun`) | fluxo interativo completo |
| `lucky <termo>` | baixa direto os primeiros resultados (`-n` define quantos) |
| `retry [PASTA]` | repete só as faixas que ficaram para trás |
| `sync-playlist <URL>` (alias `sp`) | mantém uma playlist do Tidal e a pasta local em sincronia |
| `import-playlist <arquivo ou link>` (alias `ip`) | TXT, CSV, JSON ou links públicos de ListenBrainz, Deezer e Tidal |
| `export-playlist <URL>` | salva um manifesto JSON `ultra-playlist` |
| `fila baixar` | baixa a fila de links do Atalho |

## Biblioteca

| Comando | O que faz |
|---|---|
| `tags [PASTA]` | corrige tags e capas pelos metadados atuais |
| `lyrics [PASTA]` | completa letras locais |
| `inspect [ARQUIVO_OU_PASTA]` | inspetor completo (tags, capa, letra, autenticidade espectral) |
| `duplicates [PASTA]` | lista faixas repetidas; `--mover` leva as sobras para `_duplicatas` |
| `cleanup [PASTA]` | temporários abandonados e pastas vazias (simula por padrão) |
| `organize [PASTA]` | reaplica os formatos de nome, com `--dry-run` e `--undo` |
| `scan`, `library`, `sync-favorites`, `artists`, `sync-db`, `watch` | catálogo local, veja [[Biblioteca]] |
| `stats` | estatísticas do que você baixou |

## Conta e configuração

`login`, `logout`, `user`, `config` (`get`, `set`, `path`, `completar`, `preferencias`, `reset`, `perfis`), `doctor`, `update`, `completion bash|zsh|fish`.

## Opções úteis do `dl`

| Flag | Efeito |
|---|---|
| `-q N` | qualidade (0 a 4) |
| `-d PASTA` | pasta de destino |
| `-ff`, `-tf` | formatos de pasta e de faixa |
| `--max-workers N` | `1` = sequencial com barra; maior = paralelo (padrão 3) |
| `--delay SEG` | força sequencial, com intervalo entre faixas |
| `--dry-run` | lista sem gravar nada |
| `--tag-only` | reaplica tags no que já está no disco |
| `--since 2020 --before 2021-06-30` | filtra por data de lançamento |
| `-b blacklist.txt` | pula o que estiver na lista |
| `--no-lyrics`, `--no-lyrics-fallback`, `--no-lrc-files` | controles de letra |
| `--no-cover`, `--og-cover`, `--no-credits`, `--with-credits` | capa e créditos |
| `--multi-tags` | campos multivalorados |
| `--musicbrainz` | IDs do MusicBrainz (opt-in) |
| `--remux MODO` | como remuxar o Hi-Res: `auto`, `python`, `ffmpeg` ou `none` |
| `--video-quality NÍVEL` | qualidade dos vídeos: `low`, `medium` ou `high` |
| `--limit-rate 2M`, `--proxy URL`, `--perfil NOME` | banda, proxy e conta |
| `--atalho` | modo para o Atalho do iOS |
| `--webhook`, `--ntfy`, `--rescan`, `--events`, `--on-*` | hooks |

Flags globais: `--quiet`, `-v`, `--no-color`, `--ui`, `--layout`, `--log-level`, `--proxy`. Valem antes e depois do subcomando.

## Modo sequencial x paralelo

- **Sequencial** (`--max-workers 1`): uma faixa por vez, com barra de progresso e a árvore ao vivo. Melhor para conexões instáveis.
- **Paralelo** (`--max-workers N`, N > 1): várias faixas ao mesmo tempo; cada uma fecha num bloco único com `Arquivo`/`Origem`/`Letras`.
- `--delay` sempre força o modo sequencial.

## Códigos de saída

`0` deu certo, `1` algo falhou, `2` uso ou configuração inválidos, `130` Ctrl+C. Um item que quebra no meio de um lote conta como falha dele e os próximos continuam.

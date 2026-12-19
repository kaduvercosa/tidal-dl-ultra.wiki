# Biblioteca

O programa mantém um **catálogo local** (`library.db`, ao lado do `config.ini`) para responder: o que tenho na conta e o que tenho no disco? O catálogo, o banco de duplicatas, a sentinela e os nomes de pasta são os mesmos do [qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra), então uma biblioteca mista funciona nos dois programas.

## Retomada inteligente

- Durante o download a pasta fica `[IN PROGRESS]`. Se algo falha, vira `[INCOMPLETE]` e a próxima execução baixa só o que faltou.
- Cada faixa que não baixou deixa um marcador `<nº>. <título> [INDISPONÍVEL].missing.txt`, que some quando ela baixa numa nova tentativa.
- A sentinela `.streamrip.json` de cada álbum registra o que faltou e por quê. Arquivos temporários usam `~tmp_`.
- `tidal-dl retry [PASTA]` repete só as faixas pendentes, na mesma pasta. Faixa que segue indisponível não conta como falha. Álbum baixado com `--no-sentinel` não tem pendência registrada.
- O banco `tidal_dl.db` evita baixar de novo o que você já tem. `tidal-dl -p` apaga esse banco (não mexe nos arquivos).

## Catálogo, scan e favoritos

```bash
tidal-dl sync-favorites                    # diff (novos e removidos) e atualiza o catálogo
tidal-dl sync-favorites --download-new     # baixa o que foi favoritado desde a última vez
tidal-dl sync-favorites --download-missing --limit 20 -y
tidal-dl scan "/musica"                    # casa pastas do disco com o catálogo (offline)
tidal-dl library                           # status; também: missing, history, reconcile, review, reset-stuck
tidal-dl doctor                            # diagnóstico, somente leitura
```

Em biblioteca grande: `sync-favorites` (sem baixar), depois `scan`, e só então `--download-missing`.

O `scan` decide por: tag `TIDALALBUMID`, UPC, nome exato e correspondência aproximada. Só marca sozinho quando o resultado é único e a contagem de faixas bate; dúvida vai para revisão manual. Pastas `[INCOMPLETE]` nunca viram "completas" e multi-disco conta como um álbum. Sentinelas do Qobuz entram no mesmo catálogo por `library reconcile`.

`library review [DIR]` faz uma revisão local de tags, capas, letras e limpeza, sem API e sem alterar nada (`--json`, `--report` para HTML/CSV, `--duplicates`, `--catalog`).

## Organização

| Comando | O que faz |
|---|---|
| `duplicates [PASTA]` | lista faixas repetidas (`--por-isrc`, `--versoes`, `--historico`). `--mover` leva as sobras para `_duplicatas` e `--desfazer` reverte. **Nunca apaga.** |
| `cleanup [PASTA]` | temporários abandonados e pastas vazias. Simula por padrão; `--apagar` executa |
| `organize [PASTA]` | reaplica os formatos de nome, sem rede, sem sobrescrever destinos, com `--dry-run` e `--undo` |
| `inspect [ARQ_OU_PASTA]` | `--resumo`, `--auditar`, `--completo`, `--comparar`, `--abrir`, `--json` |
| `sync-db [PASTA]` | restaura no banco os IDs das faixas que já estão na pasta |
| `--find-duplicates [PASTA]` | duplicatas por fingerprint de áudio (extra `duplicates` e `fpcalc`) |

## Playlists

```bash
tidal-dl import-playlist playlist.csv                            # TXT, CSV ou JSON
tidal-dl import-playlist https://listenbrainz.org/playlist/UUID  # ou link público do Deezer/Tidal
tidal-dl import-playlist playlist.csv --dry-run                  # quantas faixas têm correspondência
tidal-dl export-playlist https://tidal.com/browse/playlist/UUID --output mix.ultra.json
tidal-dl sync-playlist https://tidal.com/browse/playlist/UUID    # pasta ⇄ playlist
```

- O matching aceita sozinho a partir de 75% de similaridade e pergunta nas dúvidas (60 a 75%). `--auto` aceita sem perguntar. Com ISRC no manifesto, o ISRC exato vale antes de título e artista.
- Spotify, Apple Music, YouTube e Qobuz não abrem por link sem login: exporte para CSV/JSON e importe o arquivo.
- `sync-playlist` baixa o que falta, move o que saiu para `_removidas/` (nada é apagado) e reescreve o `.m3u8`.
- **Limite:** o cliente da API só lê playlists e favoritos. Criar playlist na conta Tidal não é possível; o destino é a pasta local `Playlist/<nome>` com `.m3u8`.

## Artistas

`tidal-dl artists` sincroniza artistas favoritados e discografias no catálogo e mostra quem tem lançamento novo pendente (`m 1,3` marca como conferido, `o N` abre o perfil, `--modo sorteio` sorteia um).

## Estatísticas

`tidal-dl stats` resume o que você baixou (`--artistas` lista todos, `--json` para scripts).

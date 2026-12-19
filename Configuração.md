# Configuração

O arquivo é o `config.ini` (seção `[tidal]`). A precedência é: **linha de comando > variável de ambiente > `config.ini` > padrão**.

| Ambiente | Pasta |
|---|---|
| a-Shell | `$TIDAL_DL_IOS_HOME/tidal-dl/` (ou `~/Documents/tidal-dl/`) |
| Linux e macOS | `~/.config/tidal-dl/` |
| Windows | `%APPDATA%\tidal-dl\` |
| Qualquer um | `$CONFIG_DIR/tidal-dl/` (tem prioridade) |

## Comandos de configuração

```bash
tidal-dl config                   # mostra tudo (alias: cfg; o mesmo que -sc)
tidal-dl config path              # caminho do config.ini
tidal-dl config get quality       # lê uma chave
tidal-dl config set quality 2     # grava, validando
tidal-dl config completar         # acrescenta as chaves que faltam, com o padrão
tidal-dl config preferencias      # menu guiado; só grava depois de confirmar
tidal-dl config reset             # assistente de novo (atalho: -r)
tidal-dl config perfis            # perfis de conta e o que está em uso
```

## Chaves principais

| Chave | Efeito |
|---|---|
| `directory`, `video_directory` | pastas de músicas e de vídeos |
| `quality`, `video_quality`, `allow_quality_fallback` | qualidade pedida e fallback |
| `folder_format`, `track_format`, `playlist_folder` | modelos de nome |
| `embed_art`, `save_cover_file`, `og_cover` | capa embutida, `cover.jpg` e capa Apple HQ |
| `lyrics`, `lyrics_fallback`, `lyrics_providers`, `lyrics_translation_lang`, `save_lrc`, `embed_lyrics`, `only_synced_lyrics` | letras |
| `max_workers` | downloads em paralelo (padrão 3) |
| `multi_value_tags`, `artists_with_comma` | campos multivalorados |
| `no_credits`, `musicbrainz`, `no_*_tag` | créditos, MusicBrainz e toggles de tags |
| `limit_rate`, `proxy`, `retries` | banda, proxy e tentativas |
| `accent_color` | cor de destaque (`R;G;B`) |
| `disable_keyring` | token em arquivo em vez do keyring |

Chaves antigas (`default_quality`, `no_fallback`, `fetch_lyrics`, `no_lrc_files`, `cover_size`, `default_folder`...) continuam sendo lidas. Quando as duas existem, a chave nova manda. Os nomes são os mesmos do qobuz-dl-ultra.

## Nomes de pasta e de arquivo

Padrões (os mesmos do qobuz-dl-ultra):

- pasta: `{release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]`
- faixa: `{track_number}. {track_title_base} {explicit}` (título sem a versão, explícito como `🅴`)
- playlist: `Playlist/{playlist_title}`, com faixas `artista - título` e sem índice

Variáveis da pasta: `{release_type}`, `{album_artist}`, `{album_title}`, `{album_title_base}`, `{year}`, `{quality_tag}`, `{format}`, `{bit_depth}`, `{sampling_rate}`, `{album_id}`, `{label}`, `{upc}`, `{track_count}`...
Variáveis da faixa: `{track_number}`, `{disc_number}`, `{track_title}`, `{track_title_base}`, `{track_artist}`, `{explicit}`, `{track_id}`, `{isrc}`...
Variáveis da playlist: `{playlist_title}`, `{playlist_id}`, `{creator}`.

Detalhes que valem saber:

- A pasta nasce provisória e é **corrigida no fim do download** pela qualidade real entregue. Renomear nunca sobrescreve uma pasta existente.
- Álbum misto sai explícito, por exemplo `[FLAC 24／96 · 16／44.1]`.
- Caracteres ilegais no Windows viram fullwidth (`AC／DC`) e nomes longos são truncados no meio.
- Quem já tem `folder_format`/`track_format` no `config.ini` continua com o seu formato.
- `{release_type}` segue a mesma regra nos dois programas: até 3 faixas é Single, 4 a 7 é EP, mais de 7 é Album.
- Multi-disco usa subpastas `CD 01`, `CD 02` (`--multiple-disc-one-dir` junta tudo; `--continuous-track-numbers` numera de 1 a N).

## Várias contas

```bash
tidal-dl --perfil trabalho dl "<URL>"     # usa (ou cria) o perfil "trabalho"
tidal-dl config perfis                    # lista os perfis
export TIDAL_DL_PROFILE=trabalho          # vale para a sessão
tidal-dl --perfil NOME login              # login de um perfil novo
```

Cada perfil tem `config.ini`, token, bancos (`tidal_dl.db`, `library.db`) e fila próprios, em `perfis/NOME/`.

## Variáveis de ambiente

| Variável | Para quê |
|---|---|
| `TIDAL_DL_PROFILE` | perfil de conta |
| `TIDAL_DL_IOS_HOME` | pasta base no a-Shell |
| `TIDAL_DL_PROXY` | proxy (a flag `--proxy` vence) |
| `TIDAL_DL_DISABLE_KEYRING` | `1` = token em arquivo; `0` = keyring |
| `TIDAL_DL_BOX`, `TIDAL_DL_BOX_WIDTH` | desenho e largura das caixas |
| `TIDAL_DL_FILA_DIR` | pasta da fila do Atalho |
| `TIDAL_DL_MXM_TRADUCAO`, `TIDAL_DL_MXM_ISRC` | `off` desliga tradução/ISRC do Musixmatch |
| `TIDAL_DL_CLIENT_ID`, `TIDAL_DL_CLIENT_SECRET`, e as variáveis `_PKCE` | credenciais de cliente OAuth |
| `CONFIG_DIR` | pasta de configuração (nos dois programas) |

A precedência do proxy é: `--proxy` > `TIDAL_DL_PROXY` > `config.ini` > `HTTPS_PROXY` > `ALL_PROXY`. Vale para download, letras, hooks, fila e `update`. A lista completa está no [README](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/README.md).

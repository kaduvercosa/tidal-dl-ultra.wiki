# Configuração

Arquivo `config.ini` (seção `[tidal]`). Precedência geral: **flag da
linha de comando > variável de ambiente (quando existe) > config.ini >
padrão**. `tidal-dl config` mostra os valores em vigor em painel;
`config set chave valor` grava validando e mostra o painel
`OPÇÃO ALTERADA` (ao trocar `accent_color`, já sai na cor nova);
`config preferencias` edita as opções comuns em menu guiado e só grava
após confirmação; `config completar` acrescenta as chaves que faltam;
`config show --json` redige segredos. Chave desconhecida ou valor
inválido é erro claro, nunca silêncio — exceção: `accent_color` inválido
cai na cor padrão com aviso (e `WARN` no `doctor`), sem bloquear comando.

## Onde fica o config.ini

| Ambiente | Pasta |
|---|---|
| a-Shell | `$TIDAL_DL_IOS_HOME/tidal-dl/` (ou `~/Documents/tidal-dl/`) |
| Linux/macOS | `~/.config/tidal-dl/` |
| Windows | `%APPDATA%\tidal-dl\` |
| Qualquer | `$CONFIG_DIR/tidal-dl/` (tem prioridade) |

Ao lado ficam `credentials.json` (token `0600`), `library.db`,
`tidal_dl.db` e os perfis (`perfis/NOME/`). Confira com
`tidal-dl config path` e `tidal-dl doctor`.

## Chaves principais

| Chave | Padrão | Significado |
|---|---|---|
| `directory` / `video_directory` | `TidalDownloads` / `TIDAL Vídeos` (no a-Shell, dentro de `~/Documents`) | destino de áudio/vídeo; destino indisponível usa o padrão do dispositivo só na operação, com aviso, sem alterar o config |
| `quality` | máxima | nível pedido 0–4 (a qualidade exibida é a real entregue) |
| `allow_quality_fallback` | ligado | descer um degrau só quando a API confirma indisponibilidade |
| `folder_format` / `track_format` / `playlist_folder` | ver [[Qualidade-e-vídeo]] | templates de pasta/faixa/playlist (`{quality_tag}`, `{album_artist}`, `{track_number}`...) |
| `max_workers` | `3` | faixas em paralelo (1 = sequencial com barra; teto 16) |
| `adaptive_workers` | `false` | gate adaptativo conforme falhas de rede |
| `segment_workers` | `0` (automático) | segmentos DASH/HLS em paralelo por faixa |
| `download_parts` | `1` | conexões por arquivo BTS inteiro (1–4) |
| `limit_rate` | vazio (sem limite) | limite global de banda, ex. `2M` (flag `--limit-rate`, ambiente `TIDAL_DL_LIMIT_RATE`) |
| `delay` | `0` | pausa entre faixas; >0 força sequencial (Safety Delay) |
| `retries` | `5` | tentativas por download (1–10) |
| `video_quality` | `high` | `low`/`medium`/`high` |
| `remux` | `auto` | `auto`/`python`/`ffmpeg`/`none` (fMP4→FLAC, TS→MP4) |
| `embed_art` / `save_cover_file` / `embedded_art_size` / `saved_art_size` | — | capa embutida, `cover.jpg` solto, tamanhos (`org` = maior) |
| `og_cover` | `true` | capa Apple HQ com prova de identidade (UPC/ISRC...); senão capa do Tidal |
| `lyrics` / `lyrics_format` / `lyrics_location` / `lyrics_fallback` / `only_synced_lyrics` | ligado/`lrc`/`embutida`/`true`/`false` | letras, formato `lrc\|ttml\|ambos`, local `embutida\|arquivo\|ambos`, cascata, só sincronizada (legados `embed_lyrics`/`save_lrc`/`lyrics_ttml` migram) |
| `lyrics_providers` / `lyrics_word_sync` / `lyrics_translation_lang` | — | provedores, sincronia por palavra, tradução |
| `no_credits` / `no_m3u` | `false` | sem Tracklist/créditos / sem `.m3u8` de playlist |
| `multi_value_tags` | `false` | dividir tags multi-valor (`ARTIST`, gêneros...) |
| `artists_with_comma` | — | nomes com vírgula separados por `;` |
| `musicbrainz` | `false` | IDs do MusicBrainz nas tags (opt-in, correspondência estrita) |
| `verify_after_download` | `false` | verificar o áudio depois de baixar |
| `check_storage` | `true` | aviso de espaço (aviso, não derruba o lote) |
| `playlist_as_albums` / `albums_only` / `smart_discography` / `fallback_folder_format` | `false` | modos de playlist/discografia |
| `continuous_track_numbers` | `false` | numeração contínua entre discos |
| `multiple_disc_prefix` / `multiple_disc_one_dir` / `multiple_disc_track_format` | `CD`/`false`/— | pastas e nomes de disco |
| `default_limit` | `500` | limite padrão da busca (pagina de 100 em 100) |
| `interactive_layout` / `interactive_sort_date` / `interactive_skip_quality` | — | seletor interativo |
| `progress_bar` / `progress_json` | — | barra de progresso / progresso em JSON |
| `proxy` | vazio | proxy HTTP; precedência `--proxy` > `TIDAL_DL_PROXY` > config > `HTTPS_PROXY` > `ALL_PROXY`; senha redigida em qualquer saída |
| `accent_color` | — | cor de destaque: `R;G;B`, preset do assistente ou nome básico EN/pt-BR (`red`, `vermelho`); `config set` grava o `R;G;B` canônico |
| `blacklist` | `blacklist.txt` | arquivo de exclusões |
| `since_date` / `before_date` | vazio | filtro por data de lançamento (inclusivos) |
| `filter_label` | vazio | filtro por selo |
| `no_database` / `write_sentinel` / `disable_keyring` | `false`/`true`/— | sem banco de dedup / sentinela `.streamrip.json` / token em arquivo |

Tags desligáveis uma a uma: chaves `no_*_tag` (24 toggles) e
`no_link_tags`. Desligar uma tag remove só ela; valor existente nunca é
apagado por vazio vindo da API. Chaves antigas (`default_quality`,
`no_fallback`, `fetch_lyrics`, `no_lrc_files`, `cover_size`,
`default_folder`…) continuam lidas e migram para os nomes novos; a chave
nova manda quando as duas existem.

## Hooks e eventos

Desligados por padrão, nos comandos que baixam: `webhook_url`,
`webhook_secret`, `webhook_events`, `ntfy`, `ntfy_token`, `ntfy_events`,
`rescan`, `plex_url`, `plex_token`, `plex_section`, `jellyfin_url`,
`jellyfin_api_key`, `subsonic_url`, `subsonic_user`, `events_file`,
`on_complete`, `on_error`, `on_finish`, `hook_timeout`,
`hook_http_timeout`. Segredos (`webhook_url`, `webhook_secret`, `ntfy`,
`ntfy_token`, `plex_token`, `jellyfin_api_key`) não aparecem no
`config show` e `config get` os devolve como `<redacted>`. Formato dos
eventos e assinatura: `docs/EVENTOS_E_HOOKS.md` no repositório.

## Variáveis de ambiente

Prefixo `TIDAL_DL_` (os dois programas ultra leem os mesmos sufixos):
`_PROFILE`, `_IOS_HOME`, `_PROXY`, `_DISABLE_KEYRING` (`1`/`0`, vence o
config), `_BOX`/`_BOX_WIDTH`, `_FILA_DIR`/`_FILA_REDE`,
`_STARTUP_TIMING`, `_DEMORA` (`off|quiet|json`: desliga/ajusta o aviso
de demora da master, ainda não lançado — ver [[Home]]),
`_MXM_TRADUCAO`/`_MXM_ISRC`, `_<CHAVE>` de hooks (ex.:
`TIDAL_DL_WEBHOOK_URL`) e as de cliente OAuth (`TIDAL_DL_CLIENT_ID`,
`..._SECRET` e os `_PKCE` — ver [[Login]]). Sem prefixo: `CONFIG_DIR`,
`HTTPS_PROXY`/`ALL_PROXY`.

A tabela completa e validada é a do próprio programa: `tidal-dl config` e
a seção Configuração do README.

## Formatos de nomes

Padrão de pasta de álbum:
`{release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]`.
Faixa: `{track_number}. {track_title_base} {explicit}`. Playlist:
`Playlist/{playlist_title}`, com faixa `artista - título` sem índice.

Modelos de pasta aceitam campos como `{release_type}`, `{album_artist}`,
`{album_title}`, `{year}`, `{quality_tag}`, `{format}`, `{bit_depth}`,
`{sampling_rate}`, `{album_id}`, `{label}`, `{upc}` e `{track_count}`.
Faixa aceita `{track_number}`, `{disc_number}`, `{track_title}`,
`{track_title_base}`, `{track_artist}`, `{track_id}` e `{isrc}`, entre
outros. Playlist aceita `{playlist_title}`, `{playlist_id}` e
`{creator}`. Consulte `tidal-dl dl -h` para o inventário atual.

Nomes são sanitizados para os sistemas de arquivos. Multi-disco cria
subpastas `CD 01`, `CD 02`; `--multiple-disc-one-dir` reúne as faixas. O
nome pode ser corrigido ao fim conforme a qualidade entregue; destinos já
existentes não são sobrescritos. Mudanças nos formatos não renomeiam
arquivos antigos até executar `organize` ([[Biblioteca]]).

## Caminhos, perfis e segredos

O extra `all` inclui `platformdirs`, que escolhe o caminho de
configuração do sistema em macOS/Windows; sem a dependência, vale o
fallback da tabela acima (`~/.config/tidal-dl/` no macOS e
`%APPDATA%\tidal-dl\` no Windows). Os bancos, as credenciais em arquivo e
a fila ficam junto à configuração do perfil. Música (`directory`) e
vídeos (`video_directory`) são diretórios separados. No a-Shell, caminhos
relativos e `~/...` ficam sob Documents; caminhos externos, inclusive
escolhidos para iCloud Drive, permanecem externos — isso não configura
sincronização automática ([[Sincronização-e-backups]]). O destino de
áudio e vídeo é testado antes da transferência; se não puder ser criado
ou gravado, há fallback para o default do runtime, com aviso, sem alterar
o `config.ini` ([[Armazenamento-e-falhas-de-escrita]]).

Cada perfil (`--perfil NOME`, `TIDAL_DL_PROFILE`) tem `config.ini`,
credenciais, bancos e fila isolados sob `perfis/NOME/` e pode
compartilhar o diretório de mídia se configurado para isso; nome inválido
gera erro, nunca cai silenciosamente no perfil padrão — detalhes em
[[Atalho-iOS-e-perfis]]. `config set` valida os valores reconhecidos e
não altera segredos de hooks; `config get` os mascara. O token é
sensível: proteja `credentials.json`, `config.ini` e as variáveis de
ambiente ([[Login]]).

## Novidades da 0.5.11

- **Pasta só com o artista principal:** o nome da pasta usa só o
  artista principal (sem vários artistas separados por vírgula); tags
  e créditos continuam completos. Pastas antigas são reorganizadas
  pelo modo retroativo `organize` (ver [[Biblioteca]]).
- `animated_cover=false` (padrão): capa animada/canvas opt-in — ver
  [[Tags-e-capas]].
- `lyrics_auto_translation=false` (padrão): tradução automática de
  letras opt-in — ver [[Letras]].

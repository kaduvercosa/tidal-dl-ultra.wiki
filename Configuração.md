# Configuração

A configuração persistente fica em `config.ini`, seção `[tidal]`. A precedência usual é **linha de comando > variável de ambiente > `config.ini` > padrão**. O proxy segue `--proxy` > `TIDAL_DL_PROXY` > `proxy` no INI > `HTTPS_PROXY` > `ALL_PROXY`.

## Caminhos

| Ambiente | Local padrão |
|---|---|
| a-Shell | `$TIDAL_DL_IOS_HOME/tidal-dl/` ou `~/Documents/tidal-dl/` |
| Linux | `~/.config/tidal-dl/` (fallback) |
| macOS/Windows | diretório de configuração do sistema quando `platformdirs` está instalado; fallback sem a dependência: `~/.config/tidal-dl/` no macOS e `%APPDATA%/tidal-dl/` no Windows |
| qualquer | `$CONFIG_DIR/tidal-dl/` (define a pasta base prioritária) |

O extra `all` inclui `platformdirs`, que escolhe o caminho de configuração do sistema; sem a dependência, usa-se o fallback indicado. Os bancos, credenciais em arquivo e fila ficam junto à configuração do perfil. Música (`directory`) e vídeos (`video_directory`) são diretórios separados. No a-Shell, caminhos relativos e `~/...` ficam sob Documents; caminhos externos, inclusive escolhidos para iCloud Drive, permanecem externos. Isso não configura sincronização automática. Veja [[Sincronização e backups]].

No download, o destino configurado ou fornecido é tentado normalmente primeiro. Uma pasta ausente, mas criável, é criada e usada. O programa comprova que consegue gravar; se o local falhar, usa apenas para aquela operação o default do projeto, avisa o motivo e o caminho efetivo, sem mudar o `config.ini`. No a-Shell, os defaults ficam em `$TIDAL_DL_IOS_HOME/TidalDownloads` e `$TIDAL_DL_IOS_HOME/TIDAL Vídeos`; sem essa variável, ficam sob `~/Documents`. Assim, uma pasta iCloud continua sendo tentada normalmente; se estiver indisponível, a mídia e os artefatos do download vão ao default do dispositivo, com aviso. Credenciais, bancos e outros dados independentes do download não são deslocados. Se o default também não aceitar escrita, o download termina com erro explícito.

## Comandos

```sh
tidal-dl config                         # mostra a configuração (alias cfg)
tidal-dl config path                    # caminho do config.ini
tidal-dl config get quality
tidal-dl config set quality 2
tidal-dl config completar                # acrescenta chaves com padrão
tidal-dl config preferencias             # menu guiado, salva após confirmar
tidal-dl config reset                    # assistente de configuração
tidal-dl config perfis --json
tidal-dl -sc                             # atalho global para exibir config
tidal-dl -r                              # abre novamente o assistente
```

`config set` valida valores reconhecidos. Algumas chaves antigas, como `default_quality`, `no_fallback`, `fetch_lyrics`, `no_lrc_files`, `cover_size` e `default_folder`, ainda são lidas; quando coexistem com a chave atual, a atual prevalece. Configuração de segredos de hooks não pode ser alterada com `config set`; `config get` a mascara.

## Grupos de chaves

- Caminho, qualidade e vídeo: `directory`, `video_directory`, `quality`, `video_quality`, `allow_quality_fallback`, `remux`, `check_storage`, `verify_after_download`.
- Nomes/álbuns: `folder_format`, `fallback_folder_format`, `track_format`, `playlist_folder`, `multiple_disc_prefix`, `multiple_disc_one_dir`, `multiple_disc_track_format`, `continuous_track_numbers`, `albums_only`, `playlist_as_albums`, `smart_discography`, `filter_label`, `blacklist`, `since_date`, `before_date`, `no_m3u`.
- Capa e letras: `embed_art`, `save_cover_file`, `embedded_art_size`, `saved_art_size`, `og_cover`, `lyrics`, `lyrics_fallback`, `lyrics_providers`, `lyrics_word_sync`, `lyrics_translation_lang`, `save_lrc`, `embed_lyrics`, `only_synced_lyrics`.
- Execução/rede: `max_workers` (padrão 3), `delay`, `segment_workers`, `download_parts`, `adaptive_workers`, `limit_rate`, `proxy`, `retries`, `progress_bar`, `progress_json`.
- Tags/UI: `multi_value_tags`, `artists_with_comma`, `musicbrainz`, `no_*_tag`, `no_link_tags`, `accent_color`, `interactive_layout`, `default_limit`.
- Hooks: `events_file`, `on_complete`, `on_error`, `on_finish`, `webhook_events`, `ntfy_events`, `rescan`, `hook_timeout`, `hook_http_timeout` e parâmetros por serviço. Veja [[Hooks e eventos]].

Consulte `tidal-dl config get CHAVE` e a ajuda do comando para tipos e valores aceitos. A seção `[tidal]` pode conter opções avançadas além das destacadas acima.

## Formatos de nomes

Padrão de pasta de álbum: `{release_type}/{album_artist} - {album_title} ({year}) [{quality_tag}]`. Faixa: `{track_number}. {track_title_base} {explicit}`. Playlist: `Playlist/{playlist_title}`, com faixa `artista - título` sem índice.

Modelos de pasta aceitam campos como `{release_type}`, `{album_artist}`, `{album_title}`, `{year}`, `{quality_tag}`, `{format}`, `{bit_depth}`, `{sampling_rate}`, `{album_id}`, `{label}`, `{upc}` e `{track_count}`. Faixa aceita `{track_number}`, `{disc_number}`, `{track_title}`, `{track_title_base}`, `{track_artist}`, `{track_id}` e `{isrc}`, entre outros. Playlist aceita `{playlist_title}`, `{playlist_id}` e `{creator}`. Consulte `tidal-dl dl -h` para o inventário atual.

Nomes são sanitizados para os sistemas de arquivos. Multi-disco cria subpastas `CD 01`, `CD 02`; `--multiple-disc-one-dir` reúne as faixas. O nome pode ser corrigido ao fim conforme a qualidade entregue; destinos já existentes não são sobrescritos. Mudanças nos formatos não renomeiam arquivos antigos até executar `organize`.

## Perfis e variáveis

```sh
tidal-dl --perfil trabalho dl URL
export TIDAL_DL_PROFILE=trabalho
tidal-dl config perfis
```

Cada perfil tem `config.ini`, credenciais, bancos e fila isolados sob `perfis/NOME/`. Perfis podem compartilhar diretório de mídia se configurados para isso. Nome inválido gera erro, não muda silenciosamente para o perfil padrão.

| Variável | Uso |
|---|---|
| `CONFIG_DIR` | base de configuração prioritária |
| `TIDAL_DL_PROFILE` | perfil atual |
| `TIDAL_DL_IOS_HOME` | base de configuração/Documents no a-Shell |
| `TIDAL_DL_PROXY` | proxy do cliente |
| `TIDAL_DL_DISABLE_KEYRING` | `1` força token em arquivo; `0` habilita keyring |
| `TIDAL_DL_FILA_DIR`, `TIDAL_DL_FILA_REDE` | caminho da fila; `0` desliga consulta de nome remoto |
| `TIDAL_DL_BOX`, `TIDAL_DL_BOX_WIDTH` | desenho e largura de painéis |
| `TIDAL_DL_MXM_TRADUCAO`, `TIDAL_DL_MXM_ISRC` | desliga componentes Musixmatch com `off` |
| `TIDAL_DL_CLIENT_ID`, `TIDAL_DL_CLIENT_SECRET` e `_PKCE` | credenciais de app OAuth próprio |
| `TIDAL_DL_<CHAVE>` | valores de hooks, como `TIDAL_DL_WEBHOOK_URL` |

O token é sensível. Proteja `credentials.json`, `config.ini` e variáveis de ambiente; consulte [[Login e primeiros passos]] e [[Sincronização e backups]].

Chaves adicionais que valem conhecer: `disable_keyring` escolhe token em arquivo em vez do chaveiro; `default_limit` controla paginação de busca (máximo 500), `interactive_skip_quality` evita perguntar qualidade ao fim da seleção, `artists_with_comma` lista artistas com vírgula separados por `;`, `embed_art`/`save_cover_file` controlam imagem embutida/`cover.jpg`, `no_credits` desliga o encarte, e `no_*_tag` / `no_link_tags` desabilitam famílias de metadados. `config completar` inclui defaults da tabela instalada.

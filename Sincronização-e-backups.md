# Sincronização e backups

O projeto sincroniza dados específicos entre Tidal e diretórios locais. Ele não sincroniza arquivos com iCloud, Google Drive ou outro serviço de nuvem, e não oferece um comando de backup/restauração geral. No iOS, pode-se escolher uma pasta externa, como iCloud Drive, por meio do seletor de arquivos do sistema; essa é uma escolha de destino do a-Shell, não uma integração de sincronização implementada pelo `tidal-dl`.

## Favoritos e catálogo

`sync-favorites` compara os álbuns favoritados da conta Tidal com o catálogo local `library.db`. Sem flags de download, atualiza o catálogo e apresenta os novos/removidos. `--download-new` baixa os favoritos recém-adicionados; `--download-missing` baixa todos os favoritos que ainda não constam como completos. `--limit N`, `--dry-run`, `-y` e `--every MIN` controlam quantidade, simulação, confirmação e execução repetida. O modo contínuo roda em primeiro plano; não instala serviço nem agenda tarefas por conta própria.

```sh
tidal-dl sync-favorites
tidal-dl scan ~/Music
tidal-dl sync-favorites --download-missing --limit 20 -y
```

Em coleção já existente, sincronize primeiro os favoritos sem baixar; depois faça `scan` local e, então, solicite `--download-missing`. O scan funciona offline. Usa `TIDALALBUMID`, UPC, nome e correspondência aproximada. Só associa automaticamente resultados sem ambiguidade e com contagem de faixas compatível. Dúvidas ficam para revisão. Pastas incompletas não são tratadas como completas.

`library reconcile` reconcilia sentinelas locais com o catálogo; `--fix` altera o estado de itens que constam no catálogo, mas não têm pasta correspondente. `sync-db` restaura no banco de deduplicação os IDs encontrados nas tags de áudio; quando falta ID, procura por ISRC com login e valida o resultado. Essas funções atualizam bancos locais, não os favoritos ou playlists da conta.

## Playlists

`export-playlist URL --output ARQUIVO.json` exporta metadados e ISRC para o manifesto portátil Ultra Playlist, sem áudio ou credenciais. `import-playlist` aceita TXT, CSV e JSON exportados e algumas playlists públicas por link. Faz matching com o catálogo Tidal e grava faixas numa pasta local, com `.m3u8`. Spotify, Apple Music, YouTube e Qobuz não são importados por link direto sem login nesses serviços; exporte um arquivo compatível.

`sync-playlist URL` compara uma playlist Tidal com a pasta local: baixa itens ausentes, reescreve `.m3u8` na ordem atual e move faixas que saíram para `_removidas/`. Não apaga essas faixas. Arquivos sem `TIDALTRACKID` são reconhecidos por ISRC ou título e artista e não são removidos. A remoção local só ocorre depois que todos os downloads novos dão certo. Antes de escanear, o comando valida o destino efetivo; se o configurado estiver indisponível, usa o fallback anunciado. Se nem o fallback aceitar escrita, encerra sem escanear nem remover arquivos. Por padrão, o comando pede confirmação; `-y` pula a pergunta. Veja [[Armazenamento e falhas de escrita]].

O cliente do projeto lê playlists e favoritos, mas não cria nem altera playlists na conta Tidal. A sincronização é da pasta local em relação à playlist remota.

## Armazenamento local, iCloud e cópias de segurança

Em desktop, `config.ini`, tokens, bancos e fila ficam sob a pasta de configuração do perfil. A música e o vídeo ficam nos diretórios configurados separadamente. No a-Shell, por padrão, a configuração fica em `~/Documents/tidal-dl/` e downloads em `~/Documents/TidalDownloads/`. Um caminho externo selecionado via Arquivos, inclusive iCloud Drive, é usado como caminho externo. O app e o iOS controlam disponibilidade, sincronização e armazenamento desse local.

Para fazer backup, copie por meios do sistema os arquivos de mídia e, se quiser preservar o estado do programa, a pasta de configuração inteira do perfil. Ela pode conter `config.ini`, `credentials.json`, `tidal_dl.db`, `library.db`, sentinelas, journals e a fila. `credentials.json` contém token OAuth: mantenha-o privado e protegido. Se a autenticação estiver no keyring, ela não está dentro da cópia dos arquivos; será necessário autenticar novamente ou exportar o segredo pelo mecanismo seguro do sistema. O programa não fornece exportação segura de tokens.

Os comandos de `--undo` desfazem operações específicas registradas por tags/letras e `organize`; não substituem backup dos arquivos. `organize` move/renomeia mídia e seus arquivos adjacentes; destinos existentes não são sobrescritos. Antes de aplicar organização em lote, faça cópia independente. Para prévia sem mudanças, use `organize --dry-run`. Veja [[Biblioteca]] e [[iOS e a-Shell]].

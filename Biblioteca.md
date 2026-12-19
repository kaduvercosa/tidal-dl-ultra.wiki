# Biblioteca

O catálogo local (`library.db`, ao lado do `config.ini`) relaciona o que há na conta e no disco. O catálogo, banco de deduplicação, sentinelas e formatos de nomes são compartilhados com [qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra), permitindo uma biblioteca local mista. Consulte [[Sincronização e backups]] para a diferença entre catálogo, conta e arquivos.

## Retomada inteligente

- Durante download, a pasta recebe `[IN PROGRESS]`; se restarem faixas, é marcada `[INCOMPLETE]`. Repetir o download ou `tidal-dl retry [PASTA]` busca apenas pendências registradas.
- Uma faixa que não baixa pode deixar `<nº>. <título> [INDISPONÍVEL].missing.txt`; a sentinela `.streamrip.json` guarda estado e motivos. O marcador some quando a faixa baixa numa nova tentativa. Temporários podem usar prefixo `~tmp_`.
- Faixas ainda indisponíveis não são tratadas como falha recuperável pelo retry. `--no-sentinel` impede registrar estado e, portanto, retomar essas pendências.
- `tidal_dl.db` deduplica downloads; `tidal-dl -p` apaga apenas esse banco, não os arquivos de áudio. Não use o banco como substituto de uma cópia da mídia.

## Catálogo, scan e favoritos

```sh
tidal-dl sync-favorites                    # atualiza favoritos no catálogo e mostra diff
tidal-dl sync-favorites --download-new     # baixa favoritos recentes
tidal-dl sync-favorites --download-missing --limit 20 -y
tidal-dl scan ~/Music                     # relaciona pastas ao catálogo; offline
tidal-dl library                           # status e subcomandos de biblioteca
tidal-dl doctor                            # diagnóstico somente leitura
```

Para coleção grande: `sync-favorites` sem baixar, depois `scan`, e só então `--download-missing`. O `scan` cruza `TIDALALBUMID`, UPC, nome e correspondência aproximada; só associa sozinho quando o resultado é único e a contagem de faixas bate. Ambiguidade vai para revisão. Pastas `[INCOMPLETE]` não viram completas; multi-disco conta como um álbum. `library reconcile` lê o estado das pastas/sentinelas; `--fix` altera o catálogo para refletir pastas ausentes. `library history` lista sincronizações; `missing` e `review` ajudam a auditar; `reset-stuck` libera itens presos.

`sync-db [PASTA]` varre tags para restaurar IDs Tidal ausentes no banco de downloads; quando não há ID, pode consultar por ISRC e requer login. `artists` sincroniza artistas favoritados e discografias (álbuns, EPs e singles) no catálogo e mostra lançamentos pendentes. Também pode sincronizar uma checklist do Apple Notas: `artists --sincronizar-checklist [ARQUIVO]` usa por padrão `tracklist-artists.txt` ao lado do `config.ini`, com entradas que incluem nome, `TIDAL_ID` e URL. `--espelhar` faz a checklist comandar os estados no banco; `--atualizar-seguidos` atualiza a lista via API e requer login. A saída `--json` inclui artistas seguidos que faltam na nota. Não cria playlist de controle na conta, que a API usada não permite.

## Revisão, organização e duplicatas

`library review [DIR]` analisa tags, capa, letras, limpeza e catálogo local, sem API e sem alterar arquivos por padrão; opções incluem `--json`, `--report`, `--duplicates` e `--catalog`.

| Comando | Ação e segurança |
|---|---|
| `duplicates [PASTA]` | Lista por ISRC/histórico/versões; `--mover` move excedentes para `_duplicatas/`, nunca apaga; `--desfazer` reverte a operação registrada. |
| `--find-duplicates [PASTA]` | Opção global: tenta agrupar por fingerprint Chromaprint/AcoustID. Precisa do extra `duplicates` e do executável externo `fpcalc`; sem isso usa outros critérios. |
| `cleanup [PASTA]` | Procura temporários abandonados e pastas vazias; simula por padrão. `--apagar` aplica exclusões. |
| `organize [PASTA]` | Reaplica `folder_format`/`track_format` sem rede e sem sobrescrever destinos. `--dry-run` simula; `--undo` reverte movimentos registrados. Não substitui backup dos arquivos. |
| `inspect [ARQ_OU_PASTA]` | `--resumo`, `--auditar`, `--completo`, `--comparar`, `--abrir`, `--json`; parte espectral requer `numpy`, verificação integral usa FFmpeg. |
| `stats` | Estatísticas locais; `--artistas` e `--json`. |

Antes de mover ou apagar arquivos em lote, revise a prévia e faça uma cópia independente. Operações `--undo` guardam journal, não mídia. Para opções de tags, veja [[Tags e capas]].

## Playlists

```sh
tidal-dl import-playlist playlist.csv
tidal-dl import-playlist playlist.csv --dry-run
tidal-dl export-playlist https://tidal.com/browse/playlist/UUID --output mix.ultra.json
tidal-dl sync-playlist https://tidal.com/browse/playlist/UUID
```

Importação aceita links públicos de ListenBrainz, Deezer e Tidal; arquivos TXT (artista — título), CSV (`artist,title`) e JSON (Spotify/Exportify, ListenBrainz JSPF ou histórico, Last.fm e manifestos Ultra Playlist). `-n/--name` escolhe nome da pasta local. Matching exato de ISRC tem prioridade; sem ISRC, usa título/artista e similaridade, perguntando nas dúvidas; `--auto` aceita correspondências a partir de 60%. `--dry-run` consulta e conta correspondências sem baixar nem gravar. Veja `import-playlist -h` para formato e comportamento atuais. Links de Spotify, Apple Music, YouTube e Qobuz não são lidos diretamente sem autenticação nesses serviços; exporte CSV/JSON compatível.

`sync-playlist` baixa itens que faltam, reescreve `.m3u8` na ordem da playlist e move o que saiu para `_removidas/`, sem apagar. Só remove depois de baixar com êxito os itens novos. O cliente lê playlists e favoritos; não cria nem edita playlist na conta Tidal. Detalhes de fluxo e limites em [[Sincronização e backups]].

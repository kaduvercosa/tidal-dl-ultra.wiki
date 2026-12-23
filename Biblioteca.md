# Biblioteca

O catálogo local (`library.db`, ao lado do `config.ini`) relaciona o que
há na conta e no disco. Catálogo, banco de deduplicação, sentinelas e
formatos de nomes são compartilhados com o qobuz-dl-ultra, permitindo uma
biblioteca local mista. A diferença entre catálogo, conta e arquivos — e o
que **não** é sincronizado com a nuvem — está em
[[Sincronização-e-backups]].

## Retomada inteligente

- Durante o download, a pasta recebe `[IN PROGRESS]`; se restarem faixas,
  é marcada `[INCOMPLETE]`. Repetir o download ou `tidal-dl retry [PASTA]`
  busca apenas as pendências registradas (ver também
  [[Qualidade-e-vídeo]]).
- Uma faixa que não baixa pode deixar
  `<nº>. <título> [INDISPONÍVEL].missing.txt`; a sentinela
  `.streamrip.json` guarda estado e motivos. O marcador some quando a
  faixa baixa numa nova tentativa. Temporários podem usar o prefixo
  `~tmp_` (staging — ver [[Armazenamento-e-falhas-de-escrita]]).
- Faixas ainda indisponíveis não são tratadas como falha recuperável pelo
  `retry`. `--no-sentinel` impede registrar estado e, portanto, retomar
  essas pendências.
- `tidal_dl.db` deduplica downloads; `tidal-dl -p` apaga apenas esse
  banco, não os arquivos de áudio nem o `library.db`. Não use o banco
  como substituto de uma cópia da mídia.

## Catálogo, scan e favoritos

```sh
tidal-dl sync-favorites                    # atualiza favoritos no catálogo e mostra o diff
tidal-dl sync-favorites --download-new     # baixa favoritos recentes
tidal-dl sync-favorites --download-missing --limit 20 -y
tidal-dl scan ~/Music                      # relaciona pastas ao catálogo; offline
tidal-dl library                           # status e subcomandos de biblioteca
tidal-dl doctor                            # diagnóstico somente leitura
```

Para coleção grande: `sync-favorites` sem baixar, depois `scan`, e só
então `--download-missing`. O `scan` cruza `TIDALALBUMID`, UPC, nome e
correspondência aproximada; só associa sozinho quando o resultado é único
e a contagem de faixas bate. Ambiguidade vai para revisão. Pastas
`[INCOMPLETE]` não viram completas; multi-disco conta como um álbum.
`library reconcile` lê o estado das pastas/sentinelas; `--fix` altera o
catálogo para refletir pastas ausentes. `library history` lista
sincronizações; `missing` e `review` ajudam a auditar; `reset-stuck`
libera itens presos; `unmark` desmarca um item.

`sync-db [PASTA]` varre as tags para restaurar IDs Tidal ausentes no
banco de downloads; quando não há ID, pode consultar por ISRC e requer
login. `artists` sincroniza artistas favoritados e discografias (álbuns,
EPs e singles) no catálogo e mostra lançamentos pendentes. Também pode
sincronizar uma checklist do Apple Notas:
`artists --sincronizar-checklist [ARQUIVO]` usa por padrão
`tracklist-artists.txt` ao lado do `config.ini`, com entradas que incluem
nome, `TIDAL_ID` e URL. `--espelhar` faz a checklist comandar os estados
no banco; `--atualizar-seguidos` atualiza a lista via API e requer login.
A saída `--json` inclui artistas seguidos que faltam na nota. Não cria
playlist de controle na conta, que a API usada não permite.

## Revisão, organização e duplicatas

`library review [DIR]` analisa tags, capa, letras, limpeza e catálogo
local, sem API e sem alterar arquivos por padrão; opções incluem
`--json`, `--report`, `--duplicates` e `--catalog`.

| Comando | Ação e segurança |
|---|---|
| `duplicates [PASTA]` | Lista por ISRC/histórico/versões; `--mover` move excedentes para `_duplicatas/`, nunca apaga; `--desfazer` reverte a operação registrada. |
| `--find-duplicates [PASTA]` | Opção global: tenta agrupar por fingerprint Chromaprint/AcoustID. Precisa do extra `duplicates` e do executável externo `fpcalc`; sem isso usa outros critérios, com aviso. |
| `cleanup [PASTA]` | Procura temporários abandonados e pastas vazias; simula por padrão. `--apagar` aplica exclusões; `--idade HORAS` muda a idade mínima dos temporários (padrão 24 h). |
| `organize [PASTA]` | Reaplica `folder_format`/`track_format` sem rede e sem sobrescrever destinos — incluindo reorganizar pastas antigas para o desenho atual (ex.: pasta só com o artista principal, desde a 0.5.11). `--dry-run` simula; `--undo` reverte movimentos registrados. Não substitui backup dos arquivos. |
| `inspect [ARQ_OU_PASTA]` | `--resumo`, `--auditar`, `--completo`, `--comparar`, `--abrir`, `--json`; parte espectral requer `numpy`, verificação integral usa FFmpeg — ver [[Inspect]]. |
| `stats` | Estatísticas locais; `--artistas` e `--json`. |

Antes de mover ou apagar arquivos em lote, revise a prévia e faça uma
cópia independente. Operações `--undo` guardam journal, não mídia. Para
tags e capas retroativas, veja [[Tags-e-capas]]; para letras, [[Letras]].
Playlists (importar, exportar e sincronizar com pasta local) estão em
[[Sincronização-e-backups]].

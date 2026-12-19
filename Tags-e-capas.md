# Tags e capas

## O que é gravado

Título, artista, álbum, faixa e disco, data, ISRC, `BARCODE` (UPC), copyright, BPM, **ReplayGain de faixa e de álbum**, capa, letra e IDs do Tidal (`TIDALTRACKID`, `TIDALALBUMID`). Os IDs permitem ao `scan` reconhecer seus álbuns com certeza. Funciona em FLAC, M4A e MP3.

Também entram `LABEL`, só `DATE` (sem `YEAR` duplicado) e um `COMMENT` técnico com fonte, qualidade, duração, tipo, lançamento, IDs e URLs. As tags que já existem no arquivo, inclusive de outro serviço, são preservadas.

Nomes de arquivo usam o artista principal: `{artist}` e `{track_artist}` priorizam créditos `MAIN`. Tags e créditos mantêm a lista completa.

## Qualidade real

O resumo mostra índice, qualidade alvo, qualidade entregue e o motivo de qualquer limitação ou fallback. Sem fonte confiável, a qualidade sai como desconhecida, nunca inventada.

O índice é um só em todo o terminal: álbum de um disco `[01/03]`, multi-disco `[01.01]` (disco.faixa), faixa avulsa `[03/12]` e playlist `[01/20]`. O `TRACKTOTAL` gravado é por disco.

## Tags retroativas

```bash
tidal-dl tags ~/Music --dry-run                  # simula, com diff por campo
tidal-dl tags ~/Music                            # corrige tags e capas pela API atual
tidal-dl tags ~/Music --tags-only                # mantém a imagem intocada
tidal-dl tags ~/Music --covers-only              # só troca a capa
tidal-dl tags --offline --tags-only --calcular-replaygain ~/Music --dry-run
```

- O gênero pode vir da Apple Music quando a correspondência do álbum é validada. Valores `None`/`null` deixam de ser gravados.
- `--calcular-replaygain` mede o áudio localmente (FFmpeg, EBU R128, -18 LUFS) e preenche só `REPLAYGAIN_TRACK_GAIN`/`PEAK` ausentes ou zerados. Valores válidos são preservados e o FFmpeg é opcional.
- `--force-covers` força a troca quando houver capa validada.
- `--multi-tags`/`--no-multi-tags` controlam os campos multivalorados: `ARTIST`, `ALBUMARTIST`, os `*SORT` e os gêneros ficam em valores separados.
- Estão disponíveis `--dry-run`, `--resume`, `--incremental`, `--undo` e `--undo-list`. Letras e `COMMENT` técnico são preservados.

## Capa Apple HQ

Com `og_cover = true` (padrão), a capa é buscada primeiro na Apple, na maior resolução que couber, com prova de identidade por UPC/ISRC (duração, posição, número de faixas, lista de faixas e imagem quando há Pillow). Sem correspondência confiável, vale a capa do Tidal. A origem fica em `COVER_SOURCE` e os links em `APPLE_MUSIC_TRACK_URL`/`APPLE_MUSIC_ALBUM_URL`. Em títulos Tidal com o sufixo `(Video Album)`, a busca ignora os clipes.

## MusicBrainz e arquivos auxiliares

- `--musicbrainz` (opt-in) grava os IDs quando título, versão, álbum e artista conferem.
- `<Álbum> - Tracklist.txt` (créditos e letras), `.report.json` + `report.html` na pasta e `collection_index.jsonl` ao lado do banco. `--no-credits` desliga o encarte.

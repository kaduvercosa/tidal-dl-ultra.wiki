# Tags e capas

## Tags durante o download

Em FLAC, M4A e MP3, o downloader preenche metadados como título/artista/álbum, faixa/disco, data, ISRC, UPC (`BARCODE`), copyright, BPM, ReplayGain disponibilizado pelo serviço, capa, letra e IDs `TIDALTRACKID`/`TIDALALBUMID`. Os IDs ajudam `scan` a identificar álbuns. `LABEL`, `DATE` sem duplicação de `YEAR` e um `COMMENT` técnico registram origem, qualidade, duração, release, IDs e URLs. Tags antigas são preservadas. Valores desconhecidos não são inventados.

Nomes priorizam artistas com crédito principal (`MAIN`), tags mantêm lista de créditos. Tags multivalor podem ser usadas com `--multi-tags`; comportamento depende de player e contêiner. O resumo de download mostra qualidade solicitada e entregue e motivo do fallback, quando conhecido. O índice exibido é contínuo no lote; `TRACKTOTAL` continua sendo por disco.

## Letras e imagens

Letras sincronizadas e planas, seus campos de origem/idioma e `.lrc` são descritos em [[Letras]]. Por padrão, capa é salva ao lado do áudio como `cover.jpg`; embutir imagem usa `embed_art`/`-e`. `embedded_art_size` e `saved_art_size` aceitam pixels, `max` ou `org`. `--no-cover` não cria arquivo externo; `--no-embed-lyrics` não afeta imagem. `--og-cover` habilita pesquisa Apple HQ; detalhes abaixo.

## Retag de arquivos existentes

```sh
tidal-dl tags ~/Music --dry-run
tidal-dl tags ~/Music --tags-only
tidal-dl tags ~/Music --covers-only
tidal-dl tags ~/Music --offline --tags-only --calcular-replaygain --dry-run
tidal-dl tags --undo-list
tidal-dl tags --undo
```

`tags` altera arquivos existentes. `--dry-run` apresenta diff por campo e não grava; `--tags-only` preserva imagem; `--covers-only` limita à capa; `--both` é o modo padrão; `--force-covers` força troca quando há imagem validada. `--resume`, `--incremental`, `--undo` e `--undo-list` gerenciam lotes/journals. Letras e `COMMENT` técnico são preservados. Campos sem valor (`None`/`null`) não são gravados, e ReplayGain zero da API não substitui valor válido já presente. `--offline` usa dados disponíveis localmente, não consulta API para renovar metadados.

`--calcular-replaygain` é retroativo, local e opcional; requer FFmpeg, calcula EBU R128 (-18 LUFS) e preenche apenas `REPLAYGAIN_TRACK_GAIN`/`PEAK` ausentes ou zerados, preservando valores válidos. Não confunda com ReplayGain de álbum/faixa que o serviço disponibiliza.

## Capa Apple HQ

`og_cover=true` torna a Apple Music a primeira fonte quando a correspondência é validada por UPC/ISRC e sinais do álbum/faixas; quando há Pillow, a imagem também participa da validação. Sem correspondência confiável, permanece a capa do Tidal. Para títulos Tidal com sufixo `(Video Album)`, a busca remove o sufixo e compara somente faixas de áudio, não clipes. `COVER_SOURCE` registra a origem e os links `APPLE_MUSIC_TRACK_URL`/`APPLE_MUSIC_ALBUM_URL` podem ser gravados. `--og-cover` pode ativar na execução. É um recurso opcional de busca, dependente de catálogo/rede; não é recurso do serviço Tidal.

## Créditos, tags e auxiliares

`--no-credits` desliga geração de `<Álbum> - Tracklist.txt`; `--with-credits` força no download. O arquivo pode incluir créditos/notas, não é backup da mídia. `--musicbrainz` é opt-in e grava IDs quando faixa/álbum/artista/versão correspondem; adiciona consultas e tempo por faixa. `--multi-tags` e `--no-multi-tags` controlam campos ARTIST/ALBUMARTIST e sort tags como valores separados.

Downloads podem criar relatório `.report.json`/`report.html` e índice `collection_index.jsonl` ao lado do banco. Diretórios e nomes definidos em [[Configuração]]. Para reversão e riscos de organização, veja [[Biblioteca]] e [[Sincronização e backups]].

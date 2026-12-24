# Tags e capas

## Tags durante o download

Em FLAC, M4A e MP3, o downloader preenche metadados como
título/artista/álbum, faixa/disco, data, ISRC, UPC (`BARCODE`),
copyright, BPM, ReplayGain disponibilizado pelo serviço, capa, letra e
IDs `TIDALTRACKID`/`TIDALALBUMID`. Os IDs ajudam o `scan` a identificar
álbuns ([[Biblioteca]]). `LABEL`, `DATE` sem duplicação de `YEAR` e um
`COMMENT` técnico registram origem, qualidade, duração, release, IDs e
URLs. Tags antigas são preservadas: valor existente nunca é apagado com
vazio, só substituído por valor novo. Valores desconhecidos não são
inventados.

Nomes priorizam artistas com crédito principal (`MAIN`); as tags mantêm a
lista de créditos. Tags multivalor podem ser usadas com `--multi-tags`
(`multi_value_tags`); o comportamento depende de player e contêiner. O
resumo de download mostra qualidade solicitada e entregue e o motivo do
fallback, quando conhecido. O índice exibido é contínuo no lote;
`TRACKTOTAL` continua sendo por disco. Tags desligáveis uma a uma:
chaves `no_*_tag` e `no_link_tags` em [[Configuração]].

## Letras e imagens

Letras sincronizadas e planas, seus campos de origem/idioma e o `.lrc`
estão em [[Letras]]. Por padrão, a capa é salva ao lado do áudio como
`cover.jpg` — que, se já existir (capa personalizada, inclusive variante
de caixa como `Cover.JPG`), nunca é sobrescrito, e falha de escrita na
capa solta vira aviso sem derrubar o download; embutir a imagem usa
`embed_art`/`-e`. `embedded_art_size` e
`saved_art_size` aceitam pixels, `max` ou `org`. `--no-cover` não cria o
arquivo externo; `--no-embed-lyrics` não afeta a imagem. `--og-cover`
habilita a pesquisa Apple HQ (abaixo).

A capa é buscada **uma vez por álbum** e reutilizada (embutida e, quando
pedido, salva como `cover.jpg`) em todas as faixas dele; em playlist, as
faixas são agrupadas por álbum e cada álbum busca a sua uma vez só. A
tela avisa esse reuso **uma única vez** por álbum — o rótulo da capa não
se repete em cada faixa da árvore. Faixa avulsa busca só a própria capa
e mantém o rótulo dela. Os tamanhos da capa Apple são sondados com HEADs
em paralelo e só o maior que couber no teto de 16 MiB é baixado, em
streaming com aborto no teto (a capa do Tidal também); álbum/faixa/
playlist já no disco não buscam capa nem gênero, salvo se faltar o
`cover.jpg` com `save_cover_file` ou com `--verify-download` — ver
[[Desempenho-e-paralelismo]].

## Retag de arquivos existentes

```sh
tidal-dl tags ~/Music --dry-run
tidal-dl tags ~/Music --tags-only
tidal-dl tags ~/Music --covers-only
tidal-dl tags ~/Music --offline --tags-only --calcular-replaygain --dry-run
tidal-dl tags --undo-list
tidal-dl tags --undo
```

`tags` altera arquivos existentes. `--dry-run` apresenta o diff por campo
e não grava; `--tags-only` preserva a imagem; `--covers-only` limita à
capa; `--both` é o modo padrão; `--force-covers` força a troca quando há
imagem validada (pode trocar por outra edição validada — use com
cautela). `--resume`, `--incremental`, `--undo` e `--undo-list` gerenciam
lotes/journals. Letras e `COMMENT` técnico são preservados. Campos sem
valor (`None`/`null`) não são gravados, e ReplayGain zero da API não
substitui valor válido já presente. `--offline` usa dados disponíveis
localmente, não consulta a API para renovar metadados.

`--calcular-replaygain` é retroativo, local e opcional; requer FFmpeg,
calcula EBU R128 (-18 LUFS) e preenche apenas
`REPLAYGAIN_TRACK_GAIN`/`PEAK` ausentes ou zerados, preservando valores
válidos. Não confunda com o ReplayGain de álbum/faixa que o serviço
disponibiliza.

## Capa Apple HQ

`og_cover=true` torna a Apple Music a primeira fonte quando a
correspondência é validada por UPC/ISRC e sinais do álbum/faixas; quando
há Pillow, a imagem também participa da validação. Sem correspondência
confiável, permanece a capa do Tidal. Para títulos Tidal com sufixo
`(Video Album)`, a busca remove o sufixo e compara somente faixas de
áudio, não clipes. `COVER_SOURCE` registra a origem e os links
`APPLE_MUSIC_TRACK_URL`/`APPLE_MUSIC_ALBUM_URL` podem ser gravados.
`--og-cover` pode ativar na execução. É um recurso opcional de busca,
dependente de catálogo/rede; não é recurso do serviço Tidal.

## Créditos, MusicBrainz e auxiliares

`--no-credits` desliga a geração de `<Álbum> - Tracklist.txt`;
`--with-credits` força no download. O arquivo pode incluir
créditos/notas; não é backup da mídia. `--musicbrainz` é opt-in e grava
IDs quando faixa/álbum/artista/versão correspondem; adiciona consultas e
tempo por faixa. `--multi-tags` e `--no-multi-tags` controlam campos
ARTIST/ALBUMARTIST e sort tags como valores separados.

Downloads podem criar relatório `.report.json`/`report.html` e o índice
`collection_index.jsonl` ao lado do banco. Diretórios e nomes estão em
[[Configuração]]. Para reversão e riscos de organização, veja
[[Biblioteca]] e [[Sincronização-e-backups]].

## Capa animada / canvas (opt-in, desde a 0.5.11)

Desligada por padrão (`animated_cover=false`; ligue com
`animated_cover=true`, `--animated-cover` ou no assistente, cujo padrão
é Não). Ligada, quando o álbum traz `videoCover` no Tidal, o vídeo
curto em loop é baixado como `canvas.mp4` ao lado das músicas, **uma
vez por álbum** (playlist como álbuns agrupa por álbum; faixa avulsa
grava na pasta dela), com aviso único
`CAPA ANIMADA: canvas.mp4 (uma vez no álbum)`. `cover.jpg` e a capa
embutida continuam intactas, arquivo existente nunca é sobrescrito,
sem canvas nada extra acontece e falha vira aviso sem derrubar as
músicas; player sem suporte ignora o arquivo. Playlist comum (pasta
única) não grava, para o `canvas.mp4` de álbuns diferentes não colidir
no mesmo nome. Pendência honesta: ainda sem validação em álbum real
com `videoCover` no iPhone/a-Shell.

## Retroativo agrupado e gênero posto (master, ainda não lançado)

Na `master` (ainda não no PyPI), o `tags` retroativo agrupa a
exibição por álbum, põe o gênero de verdade (cadeia faixa Tidal →
álbum Tidal → Apple, respeitando `multi_tags`, vazio nunca apaga) e
o COMMENT ganha categorias com endereço fixo (01–08, nota na 08),
com o retroativo forçando a ordem canônica mesmo só reordenando.
Detalhes em [[Tags-retroativas]].

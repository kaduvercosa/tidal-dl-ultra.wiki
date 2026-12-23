# Qualidade real, vídeo e Atmos

## A regra: qualidade real entregue

O programa pede exatamente a qualidade configurada e mostra a **real
entregue** de cada faixa — no cabeçalho (`Qualidade pedida: ...`, mais
`Máx. no catálogo` quando o catálogo anuncia menos), na árvore, no resumo
agrupado com codec, nas tags e no nome da pasta. Nada de taxa prometida:
sem fonte confiável, a qualidade sai como desconhecida, nunca inventada.

- Níveis (`-q/--quality`, `quality` do config, assistente ou pergunta da
  busca): `0` AAC 96 · `1` AAC 320 · `2` FLAC 16-bit/44,1 kHz · `3`
  Hi-Res legado (taxa por faixa) · `4` Hi-Res Lossless (FLAC 24-bit, taxa
  por faixa; com 4, sonda o tier máximo mesmo se o catálogo anunciar
  menos). Login por device entrega só AAC 320 — [[Login]].
- Só desce um degrau quando a API confirma que o tier está indisponível
  (`--no-fallback` desliga; `allow_quality_fallback` no config); falha de
  rede, autenticação, rate limit ou manifesto inválido não vira fallback
  silencioso. O resumo mostra por item: índice, qualidade alvo, entregue
  e o motivo de qualquer limitação/fallback.
- Pasta padrão: `{release_type}/{album_artist} - {album_title} ({year})
  [{quality_tag}]` — ex.: `[FLAC 24／96]`, `[FLAC 16／44.1]`, `[AAC 320]`,
  `[ATMOS]`; álbum misto sai explícito, ex.: `[FLAC 24／96 · 16／44.1]`.
  A pasta nasce provisória (`[FLAC]`) e é **corrigida no fim do download**
  pela qualidade real (completo, parcial, faixa avulsa, `retry`,
  `--playlist-as-albums`; playlist normal continua sem qualidade na
  pasta). `{quality}` é o tier real (`MIXED` quando misto), nunca o
  configurado; renomear nunca sobrescreve pasta existente. A barra de
  `24/96` vira fullwidth (`／`) no disco para não criar subpasta.
- Na faixa, `{format}`/`{quality_tag}`/`{quality}`/`{bit_depth}`/
  `{sampling_rate}` do `track_format` são a qualidade real daquela faixa
  (arquivo renomeado após o download); AAC não ganha bits/taxa e
  desconhecida sai vazia, sem órfão.

## Áudio protegido e Atmos

- Somente streams de áudio **sem criptografia**: se o Tidal devolver um
  stream protegido, o programa tenta a qualidade abaixo; não há
  descriptografia de áudio no projeto.
- Quando o conteúdo entregue é Atmos, ele aparece como tal na qualidade
  real/pasta (`[ATMOS]`). Não há promessa de Atmos por nível configurado:
  vale o que a conta/região/faixa entrega, e o resumo diz o que veio.

## Vídeo musical (HLS)

- `tidal-dl dl <url-de-video> --video-quality low|medium|high`
  (`video_quality` no config, padrão `high`). Álbum com vídeos: clipes em
  `TIDAL Vídeos/Albums/...` (ao lado de `TidalDownloads` por padrão, fora
  da árvore de músicas), com `[VIDEO]` na árvore e o ID do Tidal no nome
  do arquivo para evitar colisões.
- Segmentos HLS baixam em **janela paralela com escrita em ordem** (mesmo
  orçamento `--segment-workers` do DASH), retry por segmento,
  descriptografia AES-128 e escrita fora do event loop; a chave é buscada
  uma vez por URI — ver [[Desempenho-e-paralelismo]]. A AES-128 é o
  mecanismo padrão do próprio HLS (a chave vem no manifesto da sua sessão
  autenticada), não é DRM como Widevine/FairPlay; exige o extra `video`
  (cryptography) — sem ele, vídeo criptografado avisa e não derruba o
  álbum.
- Vídeo TS **sempre vira `.mp4`**, independente de ffmpeg e do
  `--remux` (que é do FLAC): remux em Python puro (H.264 + AAC, sem
  re-encode, funciona no a-Shell), ffmpeg só como plano B; sem conversão
  possível, o item falha em vez de entregar `.ts` ou um MP4 mudo:
  áudio fora de AAC-ADTS (ex.: AAC-LATM, AC-3) faz o remux Python
  falhar p/ o ffmpeg e, sem ele, o item falha. MP4 recebe
  título/artista/álbum/data/capa/`TIDALVIDEOID` nas tags.
- `--so-videos`: em álbum, playlist e artista, baixa só os vídeos e
  ignora as músicas, sem tocar a pasta nem a sentinela de áudio —
  álbum parcial continua com as pendências p/ o `tidal-dl retry`, e o
  álbum não é marcado completo. A flag não existe no
  `sync-favorites`, que sempre baixa o álbum de áudio completo.
  Clipe repetido na playlist/álbum baixa uma vez só e o resultado é
  reaproveitado nas posições repetidas.
- `--sem-videos`: o inverso — baixa só as músicas e ignora os vídeos do
  álbum/playlist/artista (junto com `--so-videos` é erro claro).
- **Honestidade:** o `--so-videos` foi confirmado no aparelho real
  (baixou só os vídeos, em MP4); o restante do caminho de vídeo foi
  testado com manifestos HLS sintéticos. Se algo não bater, avise no
  repositório.

## Retomada e marcadores

Pasta `[IN PROGRESS]` durante o download; se algo falha vira
`[INCOMPLETE]` e a próxima execução (ou `tidal-dl retry`) só baixa o que
faltou. Faixa que não baixou deixa `<nº>. <título> [INDISPONÍVEL].missing.txt`
(some quando ela baixa no retry). Dedup por banco (`tidal_dl.db`) +
sentinela `.streamrip.json` em cada álbum.

## Baixar: entradas, dry-run e lote

O `dl` baixa álbuns, faixas, playlists, discografias de artistas e
vídeos musicais a partir de links do Tidal ou de arquivos `.txt` com uma
URL por linha:

```sh
tidal-dl dl https://tidal.com/browse/album/123456
tidal-dl dl https://tidal.com/browse/track/123456 -q 2
tidal-dl dl https://tidal.com/browse/playlist/UUID
tidal-dl dl https://tidal.com/browse/artist/123 --eps
tidal-dl dl lista.txt --dry-run
```

`--dry-run` consulta e lista o que seria feito sem baixar, gravar
arquivos nem executar hooks. Em downloads em lote, um item que falha não
impede o processamento dos seguintes; o resultado e o código de saída
indicam as falhas (ver [[Comandos]]). O destino é testado antes da
transferência e a falha de escrita durante o item tem regras próprias —
[[Armazenamento-e-falhas-de-escrita]].

## Formatos e remux de áudio

O áudio lossless comum é salvo em FLAC; AAC é entregue conforme o tier
solicitado. Para Hi-Res via DASH, o Tidal fornece FLAC em MP4 fragmentado;
o remux Python do projeto junta os fragmentos sem re-encode e sem exigir
FFmpeg. `--remux auto` usa Python e FFmpeg como alternativa quando
disponível; também existem `python`, `ffmpeg` e `none`. `none` mantém o
contêiner recebido em vez de converter para FLAC. O modo efetivo e
eventuais limitações aparecem no resumo.

FFmpeg é opcional para baixar e remuxar áudio; é necessário para alguns
recursos adicionais, como `inspect --completo`, `--verify-download`
(decodifica cada faixa depois do download; não é padrão) e o cálculo
retroativo de ReplayGain. `--check-storage` é o padrão: estima e verifica
o espaço livre antes de cada álbum; `--no-check-storage` desativa.

## Filtros e organização do download

`dl` aceita `--since YYYY` e `--before YYYY-MM-DD` para filtrar datas de
lançamento, `-b ARQUIVO` para palavras da lista negra, `--albums-only`,
`--filter-label NOME`, `--smart-discography`, `--eps` e
`--playlist-as-albums`. Playlists geram `.m3u8` por padrão; `--no-m3u`
desliga o arquivo. Em álbuns multi-disco, o padrão cria `CD 01`, `CD 02`;
`--multiple-disc-one-dir` junta os arquivos, com
`--multiple-disc-track-format` para evitar colisões, e
`--continuous-track-numbers` numera as faixas de 1 a N mantendo as tags
de disco. Se já existir uma pasta de destino com o nome calculado, ela
não é sobrescrita. O programa usa `tidal_dl.db` para deduplicação;
`--no-db` desliga esse controle para a execução e `tidal-dl -p` apaga o
banco, sem apagar mídia ([[Biblioteca]]).

A numeração exibida usa `[01/03]` em álbum de um disco, `[01.01]` em
multi-disco, `[03/12]` quando o total de uma faixa avulsa é conhecido e
`[03]` quando não é; playlist usa posição/total, como `[01/20]`. O total
gravado em `TRACKTOTAL` é por disco.

## Vídeo: destino e limites

Vídeos são gravados numa árvore separada, por padrão em `TIDAL Vídeos` ao
lado da pasta de áudio; `video_directory` ou `--video-directory` mudam o
destino. Em config antiga, o padrão `TidalVideos` migra para
`TIDAL Vídeos`; destino personalizado é preservado. Não há suporte
documentado a playlists de vídeos em massa fora do processamento de links
Tidal pelo `dl`. Se `cryptography` não estiver instalada, vídeos com
AES-128 não podem ser processados: instale
`pip install 'tidal-dl-ultra[video]'` ([[Instalação]]). Áudio via DASH é
outro fluxo e não requer o extra `video`.

O opt-in `--api-v2-download` é experimental, só aceita uma URL de faixa e
requer que o app Tidal tenha acesso `THIRD_PARTY`; o fluxo normal
continua na API v1 — consulte [[Desenvolvimento]] antes de testar.

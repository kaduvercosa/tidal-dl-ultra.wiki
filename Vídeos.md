# Vídeos

```sh
tidal-dl dl https://tidal.com/browse/video/123456 --video-quality high
```

## Funcionamento e requisitos

O comando `dl` reconhece links de videoclipe Tidal, baixa segmentos HLS e junta a saída. `--video-quality` aceita `low`, `medium` ou `high` (padrão: high). Vídeo é funcionalidade implementada, mas a validação de rede usa manifestos HLS sintéticos; não foi confirmada contra o CDN real do Tidal. Disponibilidade de clipe depende do catálogo e do serviço.

Se o CDN entrega HLS AES-128, o modo necessita extra opcional `video` (`cryptography`) para descriptografar segmentos com a chave entregue pelo manifesto. Isso é suporte ao ciframento HLS; DRM Widevine/FairPlay não é implementado. Se `ffmpeg` está instalado, junta segmentos em `.mp4`; sem ele, conserva `.ts` e informa ao usuário. MP4 pode conter título, artista, álbum, data, capa e `TIDALVIDEOID`; `.ts` recebe esses metadados em um sidecar JSON adjacente. Ver [[Instalação]].

Vídeos são gravados numa árvore separada, por padrão em `TIDAL Vídeos` ao lado da pasta de áudio. `video_directory` ou `--video-directory` mudam o destino. Em config antiga, padrão `TidalVideos` migra para `TIDAL Vídeos`; destino personalizado é preservado. O ID Tidal é incluído no nome para reduzir colisões. Vídeos que acompanham álbuns ficam em `TIDAL Vídeos/Albums/...` e aparecem identificados como `[VIDEO]` no resumo, separados da árvore de áudio. O destino é testado antes do início; os caminhos de fallback e a falha local durante a escrita estão em [[Armazenamento e falhas de escrita]].

Vídeos musicais HLS não são downloads de clipes YouTube ou conteúdo protegido. Não há suporte documentado a playlists de vídeos em massa fora do processamento de links Tidal pelo `dl`.

## Diagnóstico

Se `cryptography` não estiver instalada, vídeos com AES-128 não podem ser processados. Instale `pip install 'tidal-dl-ultra[video]'`. Sem FFmpeg o resultado `.ts` é esperado, não falha; instale FFmpeg se precisar de MP4. Áudio via DASH é outro fluxo, não requer o extra `video`. Consulte [[Download e qualidade]] e [[Limitações e suporte]].

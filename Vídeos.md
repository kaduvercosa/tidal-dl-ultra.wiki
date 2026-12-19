# Vídeos

```bash
tidal-dl dl https://tidal.com/browse/video/123456 --video-quality high
```

## Como funciona

- **Qualidade:** `--video-quality low`, `medium` ou `high` escolhe a variante do HLS.
- **Criptografia:** quando o CDN usa AES-128, o programa decripta os segmentos com a chave que o próprio manifesto entrega. É o mecanismo padrão do formato HLS, não um DRM como Widevine ou FairPlay. Para isso instale o extra `video` (`cryptography`).
- **Remux:** com `ffmpeg` o resultado vira `.mp4`. Sem `ffmpeg` fica um `.ts` e o terminal avisa claramente.
- **Identificação:** o MP4 recebe título, artista, álbum, data, capa e `TIDALVIDEOID`. No caso inevitável de MPEG-TS, as mesmas informações ficam num JSON ao lado do vídeo.
- **Pastas:** vídeos ficam em `TIDAL Vídeos/Albums/...`, fora da árvore de músicas e por padrão ao lado de `TidalDownloads`. Mude com `video_directory` ou `--video-directory`. O ID do Tidal entra no nome do arquivo para evitar colisões.
- **Álbuns com vídeos:** o cabeçalho mostra a divisão por CD e a numeração dos clipes, e eles aparecem com `[VIDEO]` na árvore.

## Observação

O download de vídeo foi implementado e testado com manifestos HLS sintéticos (inclusive criptografados), mas nunca contra o CDN real do Tidal. Se algo não bater, abra uma [issue](https://github.com/kaduvercosa/tidal-dl-ultra/issues).

## Áudio protegido

Para áudio, o programa só aceita streams **sem criptografia**. Se o Tidal devolver um stream protegido, ele tenta a qualidade abaixo. Não existe descriptografia de áudio no projeto.

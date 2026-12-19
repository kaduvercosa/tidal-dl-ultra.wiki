# tidal-dl-ultra

Baixe música **Lossless e Hi-Res do Tidal** direto do terminal, inclusive no iPhone/iPad pelo a-Shell. É escrito em Python puro, sem exigir ffmpeg.

> Use apenas com a sua própria assinatura. Projeto independente, sem afiliação ao Tidal.

## Comece em 1 minuto

```bash
pip install tidal-dl-ultra
tidal-dl login
tidal-dl dl https://tidal.com/browse/album/123456
```

## O que ele faz

- **Lossless e Hi-Res:** FLAC 16-bit/44,1 kHz ou 24-bit, e AAC. Mostra a qualidade **real entregue** de cada faixa.
- **Python puro:** o Hi-Res chega como DASH e o remux para FLAC é feito em Python, sem re-encode.
- **Roda no a-Shell:** dependências sem extensão nativa e saída adaptada a tela estreita.
- **Tags completas:** ReplayGain, ISRC, UPC, IDs do Tidal, capa e letra, em FLAC, M4A e MP3.
- **Letras sincronizadas** com cascata de provedores e tradução opcional.
- **Capa Apple HQ** e links do Apple Music.
- **Vídeos musicais** (HLS) com MP4 identificado.
- **Retomada inteligente:** pastas `[IN PROGRESS]`/`[INCOMPLETE]` e `retry`.
- **Biblioteca:** catálogo local, scan, sync de favoritos, duplicatas, organize e inspect.
- **Atalho do iOS**, fila de links, perfis de conta e hooks (webhook, ntfy, Plex/Jellyfin).

## Páginas da Wiki

| Página | Para quê |
|---|---|
| [[Instalação]] | PyPI, a-Shell, Docker e extras |
| [[Login e primeiros passos]] | Entrar na conta e baixar |
| [[Comandos]] | Visão geral de comandos e flags |
| [[Configuração]] | `config.ini`, perfis, nomes de pasta e variáveis |
| [[Letras]] | Provedores, tradução e letras retroativas |
| [[Tags e capas]] | Metadados, retag, ReplayGain e capa Apple HQ |
| [[Vídeos]] | Download de clipes (HLS) |
| [[Biblioteca]] | Catálogo, scan, duplicatas, organize e playlists |
| [[iOS e a-Shell]] | iPhone/iPad, Atalhos e fila |
| [[Solução de problemas]] | Erros comuns |
| [[Desenvolvimento]] | Testes e contribuição |

## Projetos irmãos

- [qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra): o mesmo conceito para o Qobuz. Mesma organização, mesmos nomes de pasta e arquivo, mesmo catálogo.
- [ultra-core](https://github.com/kaduvercosa/ultra-core): o núcleo compartilhado pelos dois.

Uma biblioteca que mistura os dois serviços funciona com os dois programas.

README completo: [README.md](https://github.com/kaduvercosa/tidal-dl-ultra#readme).

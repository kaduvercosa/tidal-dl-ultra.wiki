# Instalação

Requisitos: **Python 3.10 ou superior** e uma assinatura ativa do Tidal. O `ffmpeg` é opcional.

## Desktop e servidor

```bash
pip install tidal-dl-ultra          # ou, na pasta do projeto: pip install ".[all]"
tidal-dl login
```

Os comandos `tidal-dl` e `tdl` ficam disponíveis. Também funciona `python -m tidal_dl`.

## Extras opcionais

| Extra | Instala | Para quê |
|---|---|---|
| `speed` | rapidfuzz, brotli | fuzzy mais rápido e respostas comprimidas |
| `analyze` | numpy | análise espectral no `inspect` |
| `keyring` | keyring | guardar o token no chaveiro do sistema |
| `video` | cryptography | decriptar segmentos AES-128 do HLS de vídeos |
| `duplicates` | pyacoustid | `--find-duplicates` por fingerprint (precisa do `fpcalc`) |
| `all` | todos | todos os extras |

## Docker (NAS)

```bash
docker build -t tidal-dl-ultra .
docker run -it -v ./config:/config -v ./downloads:/downloads tidal-dl-ultra login
```

A configuração fica em `./config/tidal-dl` e os downloads em `./downloads/TidalDownloads`. A imagem inclui `ffmpeg` e o `fpcalc` do Chromaprint.

## iPhone e iPad

Veja [[iOS e a-Shell]].

## Atualizar

```bash
tidal-dl update          # confere o PyPI e atualiza (--check só confere; -y não pergunta)
```

## Resetar e limpar

```bash
tidal-dl -r              # roda o assistente de configuração de novo
tidal-dl -p              # apaga o banco de "já baixados" (não mexe nos arquivos)
tidal-dl -sc             # mostra a configuração atual
```

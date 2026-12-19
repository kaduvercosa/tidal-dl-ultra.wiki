# Instalação

Requer Python **3.10 ou superior**. É necessária uma assinatura Tidal com acesso ao conteúdo que pretende baixar. FFmpeg é opcional para a instalação e o download de áudio.

## Desktop e servidor

```sh
pip install tidal-dl-ultra
tidal-dl login
```

Os scripts `tidal-dl` e `tdl` são instalados. Também é possível executar `python -m tidal_dl`. No checkout do projeto, instale com `pip install -e ".[all]"` para extras. Para desenvolver, consulte [[Desenvolvimento]].

## Extras opcionais

| Extra | Dependência | Recurso |
|---|---|---|
| `speed` | `rapidfuzz`, `brotli` | correspondência aproximada mais rápida e suporte a respostas comprimidas |
| `analyze` | `numpy` | parte da análise espectral de `inspect` |
| `keyring` | `keyring` | guardar token no chaveiro do sistema |
| `video` | `cryptography` | segmentos HLS de vídeo com AES-128 |
| `duplicates` | `pyacoustid` + programa externo `fpcalc` | fingerprint Chromaprint em `--find-duplicates` |
| `all` | extras acima e `platformdirs` | conveniência para desktop |

O `pip` instala `pyacoustid`, mas não instala `fpcalc`. Sem os dois, a busca por fingerprint avisa e degrada para os outros critérios de duplicata. `numpy` não é necessário para áudio; sem ele, `inspect` omite a parte espectral. Veja [[Biblioteca]].

## Docker

A imagem pode ser montada com `docker build -t tidal-dl-ultra .`. A receita do README monta `./config:/config` e `./downloads:/downloads`; a imagem inclui FFmpeg e `fpcalc`. Confira os caminhos do volume na configuração: downloads padrão ficam sob `/downloads/TidalDownloads` e configuração sob `/config/tidal-dl`.

## iPhone e iPad

Use a aplicação a-Shell. As dependências obrigatórias são Python puro e não exigem compilação nativa. O procedimento e o uso de `~/Documents` estão em [[iOS e a-Shell]].

## Atualização e configuração inicial

```sh
tidal-dl update             # consulta o PyPI e oferece atualização
tidal-dl update --check     # só consulta; código 10 indica versão nova
tidal-dl -r                 # abre o assistente novamente
tidal-dl doctor             # diagnóstico somente leitura
```

Na primeira execução de comando de download sem `config.ini`, abre o assistente de configuração. Interromper a configuração não apaga etapas já salvas. Veja [[Login e primeiros passos]].

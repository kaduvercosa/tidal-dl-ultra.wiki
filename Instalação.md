# Instalação por dispositivo

Requisito comum: Python **3.10 a 3.15** (ver [[Python]]). Dependências
obrigatórias são Python puro (`ultra-core`, `httpx`, `mutagen`,
`colorama`, `prompt_toolkit`, `tqdm`); extras compilados são opcionais e
degradam com aviso. Sem ffmpeg tudo funciona (remux FLAC é interno;
ffmpeg é plano B e serve ao `inspect --completo`/ReplayGain local).

> **Master × PyPI:** o PyPI tem a **0.5.8.5** (`ultra-core<0.9`); a
> `master` pede `ultra-core>=0.9.1,<0.10` e acumula fatias não publicadas.
> Se outro programa ultra editável subiu o ultra-core para 0.9.1 no mesmo
> ambiente, instale o tidal também editável (abaixo) ou aguarde a
> publicação — misturar publicado antigo com núcleo novo quebra.

## iPhone/iPad — a-Shell

Do PyPI (0.5.8.5, que pede `ultra-core>=0.8.2,<0.9`):

```sh
pip install "ultra-core>=0.8.2,<0.9" httpx mutagen colorama prompt_toolkit tqdm
pip install tidal-dl-ultra
export TIDAL_DL_IOS_HOME="$HOME/Documents"   # opcional: o a-Shell é detectado sozinho
python3 -m tidal_dl               # tela inicial / assistente
python3 -m tidal_dl login
```

Da master (editável, que pede `ultra-core>=0.9.1,<0.10`): instale primeiro
o ultra-core da master e depois o tidal da pasta do projeto —
`pip install -e ../ultra-core` e `pip install -e .` (ver "Editável"
abaixo). Não misture o tidal do PyPI com o ultra-core 0.9.1.

- Se `tidal-dl` não existir no PATH do a-Shell (`login: command not
  found`), use `python3 -m tidal_dl ...` ou crie o atalho
  `alias tidal-dl='python3 -m tidal_dl'` (e a mesma linha no arquivo de
  inicialização do a-Shell para valer sempre).
- Sem config, o primeiro comando de download abre o assistente em 6
  etapas (cor de destaque, login, pasta, qualidade, nomes, preferências,
  com resumo); interromper não perde cor/login já feitos. `config`,
  `doctor`, `completion`, `update` e `-sc` funcionam antes, sem assistente.
- Pastas de download ficam dentro de `Documents` (visível no app
  Arquivos): padrão `~/Documents/TidalDownloads` e `~/Documents/TIDAL
  Vídeos`. `~/...` no config é entendido dentro de `~/Documents`, não na
  raiz do container. Caminho gravado de container antigo do a-Shell (UUID
  trocado na reinstalação, mesmo sufixo `Documents/...`) é autocorrigido
  uma vez para `~/Documents/...`; pasta externa (iCloud/Arquivos) fica
  onde está, mesmo indisponível — nesse caso o download usa o padrão do
  dispositivo só naquela operação, com aviso, sem alterar o config.
- O a-Shell roda Python 3.13: caminho com `asyncio.TaskGroup` via
  ultra-core. Token em `credentials.json` `0600` (sem keyring no a-Shell).
- Deixe a tela ligada em downloads longos (o iOS suspende em segundo
  plano); em rede móvel ruim, `--concurrency 1`.
- Extras que podem não existir no a-Shell: `video` (cryptography, HLS
  AES-128 — sem ele, vídeo criptografado avisa e não derruba o álbum),
  `analyze` (numpy) e fingerprint (`fpcalc`): degradam com aviso.

## Android — Termux

```sh
pkg install python
pip install tidal-dl-ultra
tidal-dl login
```

Mesmo pacote Python puro; config em `~/.config/tidal-dl/` (ou
`$CONFIG_DIR/tidal-dl/`). Extras compilados dependem de wheel para o
Termux — sem eles, o programa degrada com aviso.

## Windows

```powershell
py -m pip install tidal-dl-ultra
tidal-dl login
```

Config em `%APPDATA%\tidal-dl\`. Caracteres ilegais em nomes viram
fullwidth (`AC／DC`) e nomes reservados (`CON`…) ganham `_`.

## macOS / Linux

```sh
python3 -m pip install tidal-dl-ultra
tidal-dl login
```

Config em `~/.config/tidal-dl/`. Para o fingerprint de duplicatas:
`apt install libchromaprint-tools` ou `brew install chromaprint`
(programa `fpcalc`, que o pip não instala).

## Docker (NAS/servidor)

```sh
docker build -t tidal-dl-ultra .
docker run -it -v ./config:/config -v ./downloads:/downloads tidal-dl-ultra login
```

Config em `./config/tidal-dl`, downloads em `./downloads/TidalDownloads`;
a imagem inclui `ffmpeg` e `fpcalc`.

## Editável (master, desenvolvimento)

Na pasta clonada do repositório (e do ultra-core, se for usar os dois da
master):

```sh
pip install -e ../ultra-core
pip install -e .
tidal-dl --help
python3 -m tidal_dl --help     # o mesmo programa como módulo
```

Para desenvolver: `pip install -e ".[dev]"` e `pytest` (testes usam um
Tidal falso, nunca tocam a rede).

## Extras opcionais

| Extra | Para quê |
|---|---|
| `speed` | rapidfuzz + brotli (match fuzzy, compressão HTTP) |
| `video` | cryptography (segmentos HLS AES-128) |
| `keyring` | cofre de credenciais do sistema |
| `analyze` | numpy (análise espectral do `inspect`) |
| `duplicates` | pyacoustid (+ programa `fpcalc` externo) |
| `all` | todos os acima + platformdirs |

```sh
pip install "tidal-dl-ultra[video,speed]"
```

Depois de instalar: [[Login]] e [[Comandos]]. Diagnóstico do ambiente:
`tidal-dl doctor` (somente leitura, sem segredos).

O `pip` instala o `pyacoustid`, mas não instala o `fpcalc`. Sem os dois, a
busca por fingerprint avisa e degrada para os outros critérios de
duplicata. O `numpy` não é necessário para áudio; sem ele, o `inspect`
omite a parte espectral ([[Biblioteca]], [[Inspect]]). É necessária uma
assinatura Tidal com acesso ao conteúdo que pretende baixar; FFmpeg é
opcional para a instalação e o download de áudio.

## Atualização e configuração inicial

```sh
tidal-dl update             # consulta o PyPI e oferece atualização
tidal-dl update --check     # só consulta; código 10 indica versão nova
tidal-dl -r                 # abre o assistente novamente
tidal-dl doctor             # diagnóstico somente leitura
```

Na primeira execução de comando de download sem `config.ini`, abre o
assistente de configuração; interromper não apaga etapas já salvas. Veja
[[Login]]. Para desenvolver, consulte [[Desenvolvimento]]; limites por
plataforma, [[Limitações-e-suporte]].

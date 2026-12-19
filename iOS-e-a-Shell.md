# iOS e a-Shell

O tidal-dl-ultra foi pensado para funcionar no iPhone e no iPad pelo [a-Shell](https://holzschu.github.io/a-Shell_iOS/): as dependências obrigatórias são Python puro, o token fica em arquivo `0600` (não há keyring) e a saída se adapta a tela estreita.

## Instalação

1. Instale o **a-Shell** na App Store.
2. Instale as dependências:
   ```sh
   pip install "ultra-core>=0.8.2,<0.9" httpx mutagen colorama prompt_toolkit tqdm
   ```
3. Instale o programa:
   ```sh
   pip install tidal-dl-ultra
   ```
4. Opcional: defina onde ficam config e downloads (`~/Documents` é visível no app Arquivos). Sem isso, o a-Shell é detectado sozinho.
   ```sh
   export TIDAL_DL_IOS_HOME="$HOME/Documents"
   ```
5. Use `python3 -m tidal_dl ...`. Para digitar só `tidal-dl`, crie `alias tidal-dl='python3 -m tidal_dl'` e coloque a linha no arquivo de inicialização do a-Shell.

## Dicas

- `directory` e `video_directory` com `~/...` são entendidos como dentro de `~/Documents`. Caminho de container antigo, sem `/Documents`, também é remapeado. Pasta externa (iCloud/Arquivos) fica onde está.
- Deixe a tela ligada em downloads longos. Em rede móvel ruim use `--concurrency 1`.
- `python -m tidal_dl doctor` mostra o que falta, sem mexer em nada.
- Sem `ffmpeg` tudo funciona: o remux FLAC é interno. Sem `numpy`, o `inspect` mostra o relatório sem o veredito espectral.
- `rapidfuzz`, `brotli` e `cryptography` ficam opcionais porque podem exigir wheels específicos no iOS.
- Os hooks `--on-*` avisam e sugerem webhook/ntfy (o iOS não cria processos).

## Baixar por um Atalho

Com `--atalho`, o download roda no **Execute Long Command** do a-Shell e avisa cada etapa no banner do iOS (barra de progresso e Dynamic Island), com terminal silencioso e resumo em texto puro para a notificação. `--atalho-json` acrescenta uma linha JSON.

```sh
# Execute Long Command (todos os links num comando só)
tidal-dl dl --atalho "LINK1" "LINK2" "LINK3"

# Atalho rápido "Adicionar à fila" (Execute Command): o link vem do Compartilhar
python3 -m tidal_dl.fila adicionar "LINK"

# Baixa os links dados e depois esvazia a fila
tidal-dl dl --atalho @fila
```

Para baixar a fila direto no a-Shell, sem o Long Command: `tidal-dl fila baixar` (o mesmo que `dl @fila`). `tidal-dl fila` lista o que espera, baixa e falhou; `fila nome LINK` mostra `[ ÁLBUM ] Artista — Título`; `fila repetir` devolve os que falharam; `fila limpar [tudo|pendentes|falhos]` apaga links.

Passo a passo completo: [`docs/IOS_ATALHO.md`](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/IOS_ATALHO.md).

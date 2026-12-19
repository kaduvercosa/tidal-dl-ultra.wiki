# iOS e a-Shell

O programa pode ser usado em iPhone/iPad pela aplicação [a-Shell](https://holzschu.github.io/a-Shell_iOS/). As dependências necessárias para o áudio são Python puro; o token fica em arquivo (0600), pois o keyring não está disponível no fluxo padrão do a-Shell. A interface adapta-se à tela estreita.

## Instalação e armazenamento

1. Instale a-Shell pela App Store.
2. Instale dependências Python compatíveis com sua versão do app. Se necessário, o README oferece a lista básica: `pip install "ultra-core>=0.8.2,<0.9" httpx mutagen colorama prompt_toolkit tqdm`.
3. `pip install tidal-dl-ultra`.
4. Opcionalmente, escolha base sob Files/Arquivos: `export TIDAL_DL_IOS_HOME="$HOME/Documents"`.
5. Use `python3 -m tidal_dl login` e `python3 -m tidal_dl dl URL`; para conveniência, configure alias `tidal-dl='python3 -m tidal_dl'` no arquivo de inicialização do a-Shell.

A configuração fica em `$TIDAL_DL_IOS_HOME/tidal-dl/` ou `~/Documents/tidal-dl/`. Caminhos `~/...` são relativos a `~/Documents` no container a-Shell, não à raiz inacessível; caminhos absolutos legados sem `/Documents` são remapeados. Um destino externo escolhido no app Arquivos, inclusive iCloud Drive, é tentado primeiro. Se a criação ou o teste inicial de escrita falhar, o áudio usa `$TIDAL_DL_IOS_HOME/TidalDownloads` ou `~/Documents/TidalDownloads`, e o vídeo usa `$TIDAL_DL_IOS_HOME/TIDAL Vídeos` ou `~/Documents/TIDAL Vídeos`. O programa avisa o motivo e o caminho efetivo, sem alterar `config.ini`; os artefatos da mídia acompanham o fallback. Falhas locais após o começo da transferência interrompem o item sem trocar de destino. Consulte [[Armazenamento e falhas de escrita]] para staging de áudio e tratamento de erros. O iOS controla a disponibilidade offline e sincronização do local externo; não há sincronizador iCloud próprio. Veja [[Sincronização e backups]].

## Limites e dicas

- Mantenha o app aberto e a tela ativa em downloads longos; iOS pode pausar/cancelar processos de fundo.
- `--concurrency 1` reduz paralelismo, útil em rede instável. Áudio não depende de FFmpeg.
- `numpy` é opcional; sem ele, inspect não mostra veredito espectral. `rapidfuzz`, `brotli` e `cryptography` são opcionais e podem exigir wheels compatíveis.
- Subprocessos `--on-*` não são executados no a-Shell; use webhook/ntfy se adequado. Veja [[Hooks e eventos]].
- Vídeo/HLS é opcional e exige `cryptography` para AES-128; suporte real do CDN não está validado, veja [[Vídeos]].

## Atalhos e fila

Para os banners e todos os detalhes de Atalho (Execute Long Command), use `--atalho`:

```sh
# Um comando para vários links; o terminal entrega resumo no fim
tidal-dl dl --atalho "LINK1" "LINK2"

# Atalho rápido Compartilhar: adiciona link à fila sem iniciar download
python3 -m tidal_dl.fila adicionar "LINK"

# Baixa links recebidos e depois processa a fila
tidal-dl dl --atalho @fila

# Ou, no a-Shell interativo
tidal-dl fila listar
tidal-dl fila baixar
tidal-dl fila repetir
```

A fila é local, um arquivo por link, sob a pasta de configuração (`fila/`), isolada por perfil. Um Atalho rápido pode acrescentar links enquanto um consumidor `--atalho @fila` está rodando; links recebidos antes da fila esvaziar são processados. Links inválidos/repetidos são rejeitados. Há um consumidor por vez; falhas ficam registradas e `fila repetir` as devolve. Ctrl+C durante link devolve o item. A CLI `tidal-dl --perfil NOME fila ...` seleciona perfil; no módulo direto `python3 -m tidal_dl.fila ...`, selecione-o com `TIDAL_DL_PROFILE=NOME`. `dl --atalho` pode retornar 0 após terminar mesmo havendo falhas, pois o Atalho recebe resumo e pode receber JSON (`--atalho-json`); sem `--atalho`, o comportamento de saída normal continua. Opções da linha de comando entram com `dl [opções] @fila`; `fila baixar` usa configuração persistente. Veja a [documentação integral de Atalho](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/IOS_ATALHO.md).

## Permissões e backup

O a-Shell precisa de acesso à rede e permissão do usuário para ler/gravar pasta externa no Files. Compartilhar um link com o Atalho não concede automaticamente acesso aos arquivos do destino. Token de login e bases do catálogo são arquivos privados; cópia no iCloud os colocaria sob políticas de sincronização do Apple ID. Prefira backup seguro e não compartilhe `credentials.json`. O projeto não oferece backup automático dos dados. Mais em [[Login e primeiros passos]] e [[Sincronização e backups]].

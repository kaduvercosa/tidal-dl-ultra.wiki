# Atalho do iOS, fila e perfis

## Baixar por um Atalho do iOS (a-Shell "Execute Long Command")

Com `--atalho`, o download roda no **Execute Long Command** do a-Shell e
avisa cada etapa no banner do iOS (barra de progresso e Dynamic Island,
anel que anda dentro da faixa), com terminal silencioso, vigia contra
travamento e banner desde o primeiro segundo. Na `master` (ainda não
lançado; PyPI segue 0.5.11), o resultado devolvido ao Atalho é **só o
resumo total da fila, em texto puro** — sem barra tqdm/progresso, log,
caixa, ANSI, JSON ou aviso intermediário; aviso relevante vai dobrado
no bloco `[ AVISOS ]` do próprio resumo e, durante a execução, só o
banner do Long Command avisa (inclusive a espera longa do aviso de
demora, em tela de até 32 caracteres com tentativa e prazo). Passo a
passo completo: `docs/IOS_ATALHO.md` no repositório.

```sh
# No Atalho, em "Execute Long Command" (todos os links num comando só):
tidal-dl dl --atalho "LINK1" "LINK2" "LINK3"

# Atalho rápido "Adicionar à fila" (Execute Command): o link vem do Compartilhar
python3 -m tidal_dl.fila adicionar "LINK"

# Execute Long Command: baixa os links dados e depois esvazia a fila, um por vez
tidal-dl dl --atalho @fila          # ou: dl --atalho LINK1 @fila

# Teste sem baixar nada (álbum, playlist e 2 faixas, com 1 falha):
python3 -m tidal_dl.atalho
```

O iOS só roda um Long Command por vez, mas o Atalho rápido (**Execute
Command**) grava links numa fila que o download em andamento lê sozinho.

## Fila de links

Baixar a fila direto no a-Shell, sem o Long Command: `tidal-dl fila
baixar` (o mesmo que `tidal-dl dl @fila`, saída normal do terminal).

| Comando | O que faz |
|---|---|
| `fila` / `fila listar` | o que espera, baixou e falhou |
| `fila adicionar LINK` | adiciona (é o que o Atalho rápido chama) |
| `fila nome LINK` | mostra `[ ÁLBUM ] Artista — Título` |
| `fila repetir` | devolve à fila os que falharam |
| `fila limpar [tudo\|pendentes\|falhos]` | apaga links |
| `fila baixar` | baixa a fila (só este pede login) |

Se algum link não baixar, ele fica guardado, o código de saída é 1 e
`fila repetir` o devolve à fila. Variáveis: `TIDAL_DL_FILA_DIR` (pasta da
fila) e `TIDAL_DL_FILA_REDE=0` (desliga a consulta do nome do link).

## Várias contas: `--perfil NOME`

Cada perfil tem `config.ini`, token (`credentials.json` `0600`, ou item
separado do chaveiro `tidal-dl-ultra:NOME`), bancos (`tidal_dl.db`,
`library.db`) e fila próprios, em `perfis/NOME/` dentro da pasta de
configuração. Sem a opção, tudo continua onde sempre esteve (perfil
padrão).

```sh
tidal-dl --perfil trabalho dl "<URL_DO_TIDAL>"   # usa (ou cria) o perfil "trabalho"
tidal-dl --perfil trabalho login
tidal-dl config perfis                           # lista os perfis e o que está em uso
export TIDAL_DL_PROFILE=trabalho                 # vale para toda a sessão do terminal
```

O nome aceita letras, números, `.`, `_` e `-` (até 32);
`padrao`/`default` significam o perfil padrão, e nome inválido encerra
com mensagem (nunca cai no padrão em silêncio). A pasta de músicas
(`directory`) é do `config.ini` de cada perfil — perfis podem apontar
para a mesma biblioteca ou para pastas diferentes. Na primeira vez que um
perfil novo baixa, o assistente roda só para ele. Com `--perfil NOME` a
fila também é a do perfil (`tidal-dl --perfil casa fila listar`; no
`python3 -m tidal_dl.fila`, vale `TIDAL_DL_PROFILE=casa`).

## Semântica da fila e permissões

A fila é local, um arquivo por link, sob a pasta de configuração
(`fila/`), isolada por perfil. Um Atalho rápido pode acrescentar links
enquanto um consumidor `--atalho @fila` está rodando; links recebidos
antes de a fila esvaziar são processados. Links inválidos/repetidos são
rejeitados. Há um consumidor por vez — se outro processo informar fila
ocupada, aguarde; se ele foi encerrado à força, a marca expira após cerca
de 30 s. Falhas ficam registradas e `fila repetir` as devolve; Ctrl+C
durante um link devolve o item. Opções da linha de comando entram com
`dl [opções] @fila`; `fila baixar` usa a configuração persistente.
`dl --atalho` pode retornar 0 após terminar mesmo havendo falhas, pois o
Atalho recebe o resumo (e pode receber JSON com `--atalho-json`); sem
`--atalho`, vale o comportamento de saída normal ([[Comandos]]).

O a-Shell precisa de acesso à rede e de permissão para ler/gravar pasta
externa no Arquivos; compartilhar um link com o Atalho não concede
automaticamente acesso aos arquivos do destino. Token de login e bases do
catálogo são arquivos privados: cópia no iCloud os colocaria sob as
políticas de sincronização do Apple ID. Prefira backup seguro e não
compartilhe `credentials.json`; o projeto não oferece backup automático
dos dados ([[Sincronização-e-backups]]).

## Fila única e 32 caracteres (master, ainda não lançado)

Na `master` (ainda não no PyPI; a 0.5.11 tem fila por
programa/perfil), a fila é **única e compartilhada** entre `udl`,
Qobuz e Tidal: qualquer porta aceita link dos dois serviços,
`tidal-dl adicionar` confirma com o nome do conteúdo, `retry` baixa
só o que faltou/falhou, o resultado devolvido é **só o resumo total
da fila em texto puro** e o banner cabe em telas de até **32
caracteres** (rotação de 2,5 s, progresso como tela principal,
parcial como estado próprio com nome e motivo). Perfil não cria fila
separada: vai gravado no item (as seções acima de fila por perfil
descrevem a 0.5.11 publicada). Detalhes em [[Fila-única]].

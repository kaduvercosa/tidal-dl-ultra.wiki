# Login e primeiros passos

## Autenticação

```sh
tidal-dl login                  # PKCE; recomendado para Lossless/Hi-Res
tidal-dl login --device         # código de dispositivo; limitado a AAC
tidal-dl user                   # conta, país, plano e qualidade máxima
tidal-dl user --json            # saída para scripts
tidal-dl logout                 # remove credenciais locais
```

No fluxo PKCE padrão, abra o link exibido, conclua a autorização e cole de volta a URL final recebida. Não cole a URL inicial de login. Se o app Tidal interceptar o redirecionamento, abra o link em outro navegador ou numa aba privada.

Opcionalmente, registre seu app no painel de desenvolvedor Tidal e configure `TIDAL_DL_CLIENT_ID_PKCE`, `TIDAL_DL_PKCE_REDIRECT_URI` e, se exigido, `TIDAL_DL_CLIENT_SECRET_PKCE`. A URI de retorno precisa coincidir com a registrada. `TIDAL_DL_PKCE_SCOPE` pode especificar escopos disponíveis para o app. O retorno local pode abrir callback loopback; no a-Shell ainda há opção de colar a URL. Nunca publique o client secret.

O token é guardado em `credentials.json` com permissão `0600`, ou no keyring quando habilitado. No a-Shell, o padrão é token em arquivo. `logout` remove o token salvo e informa se não conseguiu apagar item do keyring. Não compartilhe token nem arquivo de credenciais. Veja [[Configuração]].

## Assistente inicial

No primeiro comando de download sem configuração, o assistente orienta cor, login, pasta, qualidade, formatos de nome e preferências. É possível pular login no assistente e fazê-lo depois. `config reset` ou `-r` reabre o assistente. `doctor` não inicia o wizard e não altera nada por padrão.

## Primeiro download

```sh
tidal-dl dl https://tidal.com/browse/album/123456
tidal-dl dl https://tidal.com/browse/track/123456 -q 2
tidal-dl dl https://tidal.com/browse/playlist/UUID
tidal-dl dl https://tidal.com/browse/artist/123 --eps
tidal-dl search "nome do artista"
```

`-q` aceita valores de `0` a `4`. O padrão é Hi-Res Lossless (4), mas a disponibilidade real depende da conta e da faixa. O fluxo de login por dispositivo só autoriza AAC. O programa reporta qualidade real e pode descer de nível se a API indicar que o pedido não está disponível; veja [[Download e qualidade]].

## Diagnóstico

```sh
tidal-dl doctor
tidal-dl user --json
```

`doctor` verifica ambiente, configuração, credenciais, bancos e sentinelas sem mostrar segredos. Use `doctor --fix` somente se quiser que ajuste permissões seguras ou crie pasta de downloads faltante. Para outros problemas, veja [[Solução de problemas]].

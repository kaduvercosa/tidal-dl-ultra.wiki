# Login — PKCE × device

```sh
tidal-dl login            # PKCE: Lossless / Hi-Res (recomendado)
tidal-dl login --device   # código de dispositivo: só AAC 320 kbps
tidal-dl user             # conta, país, plano e qualidade máxima (--json p/ scripts, sem credencial)
tidal-dl logout           # apaga o token salvo neste aparelho
```

- **PKCE é o caminho do Lossless/Hi-Res.** Por padrão mantém o fluxo
  legado e pede para colar a URL final do navegador no terminal (o
  programa extrai o código localmente — nunca cole essa URL em chat nem
  compartilhe). Colar de volta a URL de login que o programa mostrou gera
  aviso e nova pergunta (até 3 vezes), sem recomeçar. Se o app do Tidal
  abrir sozinho e "engolir" o redirecionamento, abra o link de novo em
  outro navegador ou aba anônima.
- **Device (`--device`) entrega só AAC 320 kbps.** Se só baixa AAC,
  provavelmente você entrou por device: refaça o login PKCE e confira
  `tidal-dl user` (plano e qualidade máxima).
- App próprio do painel de desenvolvedor TIDAL (opcional): configure
  `TIDAL_DL_CLIENT_ID_PKCE`, `TIDAL_DL_PKCE_REDIRECT_URI` e, se o app
  exigir, `TIDAL_DL_CLIENT_SECRET_PKCE` (e `TIDAL_DL_PKCE_SCOPE`) no
  ambiente local, registrando no painel exatamente a mesma URI de retorno
  (ex.: `http://localhost:11112/callback`). Com URI loopback, o programa
  recebe o retorno localmente e valida o estado OAuth sem pedir colagem;
  se o callback local não funcionar no a-Shell, a colagem manual continua
  oferecida. Secret só no ambiente local, nunca no repositório.
- A URL de login (PKCE/dispositivo) sai no painel `LINKS`, clicável como
  um link só mesmo quebrando visualmente dentro do retângulo; sem
  cor/TTY, sai inteira numa linha, copiável (ver [[Inspect]]).
- **QR no login (desde a 0.5.11):** em tela larga, o login por código
  de dispositivo mostra um QR code (gerado com `segno`, Python puro)
  com o endereço e o código em texto abaixo, para apontar a câmera do
  celular; em tela estreita (iPhone/a-Shell) mostra só o endereço
  clicável e o código, sem QR. O QR é só um atalho visual para o mesmo
  endereço/código — nada muda no tipo de token (device continua só
  AAC 320; Lossless/Hi-Res é PKCE).

## Onde fica o token

- `credentials.json` (permissão `0600`) ao lado do `config.ini`, ou o
  keyring do sistema quando existe (extra `keyring`). **Nunca compartilhe
  esse arquivo.**
- `disable_keyring = true` força o arquivo (é o padrão no a-Shell);
  `TIDAL_DL_DISABLE_KEYRING` vence o `config.ini`. O `doctor` enxerga
  login guardado só no keyring.
- `logout` apaga o token de todos os lugares; se não conseguir apagar do
  keyring, avisa que o login pode continuar ativo (código de saída 1) em
  vez de dizer que apagou.
- `config show --json` redige segredos (inclusive senha de proxy e tokens
  de hooks); segredos de hooks nem aparecem na tabela e `config get` os
  devolve como `<redacted>`.

## Várias contas

`--perfil NOME` separa `config.ini`, token, bancos e fila por conta —
ver [[Atalho-iOS-e-perfis]]. Na primeira vez que um perfil novo baixa, o
assistente roda só para ele; depois, `tidal-dl --perfil NOME login`.

Erros comuns: "Você não está logado" → `tidal-dl login`; "Apenas prévia
(PREVIEW)" → assinatura inativa ou sem direito ao conteúdo. Mais em
[[Solução-de-problemas]].

## Assistente inicial e primeiro download

No primeiro comando de download sem configuração, o assistente orienta
cor, login, pasta, qualidade, formatos de nome e preferências. É possível
pular o login no assistente e fazê-lo depois; interromper não apaga
etapas já salvas. `config reset` ou `-r` reabre o assistente. `doctor`
não inicia o wizard e não altera nada por padrão; use `doctor --fix`
somente se quiser que ajuste permissões seguras ou crie a pasta de
downloads faltante.

```sh
tidal-dl dl https://tidal.com/browse/album/123456
tidal-dl dl https://tidal.com/browse/track/123456 -q 2
tidal-dl dl https://tidal.com/browse/playlist/UUID
tidal-dl dl https://tidal.com/browse/artist/123 --eps
tidal-dl search "nome do artista"
```

`-q` aceita valores de `0` a `4`. O padrão é Hi-Res Lossless (4), mas a
disponibilidade real depende da conta e da faixa, e o programa reporta a
qualidade real entregue — ver [[Qualidade-e-vídeo]].

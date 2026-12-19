# Login e primeiros passos

## Entrar na conta

```bash
tidal-dl login            # PKCE: Lossless e Hi-Res (recomendado)
tidal-dl login --device   # código de dispositivo: só AAC 320 kbps
tidal-dl user             # conta, país, plano e qualidade máxima (--json para scripts)
tidal-dl logout           # apaga o token salvo neste aparelho
```

No login PKCE o programa mostra um link, você entra no navegador e cola de volta a URL final. Erros comuns:

- colar de volta a URL de login que o programa mostrou (ele avisa e pergunta de novo, até 3 vezes);
- o app do Tidal abrir sozinho no fim e "engolir" o redirecionamento: abra o link de novo em outro navegador ou em aba anônima.

O token fica em `credentials.json` (permissão `0600`) ao lado do `config.ini`, ou no keyring do sistema quando existe. **Nunca compartilhe esse arquivo.**

### App próprio no painel de desenvolvedor (opcional)

Defina no ambiente local `TIDAL_DL_CLIENT_ID_PKCE`, `TIDAL_DL_PKCE_REDIRECT_URI` e, se o app exigir, `TIDAL_DL_CLIENT_SECRET_PKCE`. Com uma URI de retorno local (por exemplo `http://localhost:11112/callback`) o programa abre o navegador e recebe o retorno sozinho. O secret fica só no seu ambiente.

## Assistente de configuração

Na primeira vez que você roda um comando de download sem `config.ini`, o assistente abre sozinho em 6 etapas: cor de destaque, login, pasta de downloads, qualidade, nomes de pastas/faixas e preferências, com resumo no fim. Se você interromper, rodar de novo retoma de onde parou.

## Primeiros downloads

```bash
tidal-dl dl https://tidal.com/browse/album/123456          # álbum
tidal-dl dl https://tidal.com/browse/track/123456 -q 2     # faixa em FLAC 16-bit
tidal-dl dl https://tidal.com/browse/playlist/UUID         # playlist (+ .m3u8)
tidal-dl dl https://tidal.com/browse/artist/123 --eps      # discografia, com EPs e singles
tidal-dl dl lista.txt                                      # várias URLs, uma por linha
tidal-dl search daft punk                                  # busca com seletor
```

## Qualidades (`-q`)

| Valor | Qualidade |
|---|---|
| `0` | AAC 96 |
| `1` | AAC 320 |
| `2` | FLAC 16-bit/44,1 kHz |
| `3` | Hi-Res legado (taxa por faixa) |
| `4` | Hi-Res Lossless (FLAC 24-bit, taxa por faixa) |

O programa só desce um degrau quando a API confirma que o nível está indisponível (`--no-fallback` desliga). Falha de rede, autenticação ou limite de requisições não vira fallback silencioso.

## Conferir o ambiente

```bash
tidal-dl doctor        # somente leitura, sem mostrar segredos (--json disponível)
```

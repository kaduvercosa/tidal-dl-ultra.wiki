# Hooks e eventos

Os hooks são opcionais e ficam desligados até serem configurados. Aplicam-se a comandos que baixam, como `dl`, `lucky`, buscas interativas, `sync-playlist`, `import-playlist`, `sync-favorites`, `retry` e `fila baixar`. `--dry-run` não grava arquivo de eventos nem envia notificações ou webhooks. Veja [[Comandos]] para a lista e [[Configuração]] para precedência e arquivos.

## Eventos e saídas

`--events ARQUIVO` grava eventos NDJSON (um objeto JSON por linha); use `-` para stderr. `--progress-json` é outra saída, voltada ao progresso por faixa. Para executar uma ação local, `--on-complete COMANDO` roda após lançamento completo, `--on-error COMANDO` após lançamento incompleto e `--on-finish COMANDO` uma vez no final da sessão. O JSON do evento também é enviado no stdin do processo; variáveis `TIDAL_DL_*` contêm campos do evento. Os eventos cobrem início/fim da sessão, lançamento iniciado/concluído e faixa concluída/pulada/falha. Consulte [EVENTOS_E_HOOKS.md no repositório](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md) para o esquema de payload.

```sh
tidal-dl dl URL --events eventos.ndjson
tidal-dl dl URL --on-finish 'meu-script'
tidal-dl dl URL --webhook https://exemplo.invalid/tidal
```

Hooks de comando executam shell local e recebem ambiente e stdin, portanto só configure comandos confiáveis. O processo tem timeout configurável (`hook_timeout`). No iOS/a-Shell, o programa não abre subprocessos; `--on-*` avisa que não pode executar e recomenda webhook ou ntfy.

## Webhook, ntfy e reescaneamento

- `--webhook URL` envia POST JSON. Por padrão envia evento de lançamento concluído e de sessão concluída. `webhook_secret` adiciona assinatura HMAC-SHA256. Eventos de faixa podem ser incluídos via `webhook_events`, mas geram uma chamada por faixa.
- `--ntfy TÓPICO` usa `ntfy.sh`; uma URL completa seleciona servidor próprio. Por padrão, só envia a sessão concluída. `ntfy_token` serve para tópicos protegidos.
- `--rescan SERVIDORES` pede reindexação no fim da sessão, e apenas se ao menos um arquivo novo foi baixado. Suporta `navidrome`, `subsonic`, `gonic`, `plex` e `jellyfin`; Navidrome e Gonic usam o protocolo Subsonic. O erro de um servidor não impede os demais.

```sh
tidal-dl dl URL --ntfy minha-caixa
tidal-dl dl URL --rescan plex,jellyfin
tidal-dl dl URL --rescan navidrome
```

Rescan exige URLs e credenciais adequadas no `config.ini` ou ambiente. As chamadas de rescan seguem as APIs declaradas no código, mas não foram testadas contra servidores reais. Os hooks têm timeout HTTP e falhas viram avisos; não anulam o download. Com Ctrl+C, o programa registra interrupção sem tentar chamadas de rede.

## Proteja credenciais

A precedência é flag > variável `TIDAL_DL_*` > `config.ini`. Prefira ambiente ou arquivo de configuração protegido. `webhook_url`, assinatura, tópico/token ntfy, token Plex e chave Jellyfin são tratados como segredos: `config show` não os exibe e `config get` os mascara; `config set` não os altera. URLs podem conter credenciais, portanto não compartilhe links privados nem logs sem revisar.

Em a-Shell, webhook, ntfy e rescan usam HTTP e podem funcionar sem subprocesso. A conexão de rede continua sujeita a permissões, serviço remoto e conectividade do dispositivo. Consulte [[Solução de problemas]] se não houver notificação.
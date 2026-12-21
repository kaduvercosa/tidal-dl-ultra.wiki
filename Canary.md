# Canary — vigia da API sem conta

Workflow agendado (`.github/workflows/canary.yaml`, nome **Canário -- API
do Tidal**) que roda todo dia às 09:00 UTC (~6h de Brasília) e avisa se a
API de autenticação do Tidal mudar de formato — **sem conta e sem secrets
de sessão**. Rodar manualmente: **Actions → Canário -- API do Tidal → Run
workflow**.

- Caminho padrão: `tools/canary_check.py` exercita `device_authorization`
  (confere `deviceCode`/`userCode`/`verificationUriComplete`/`interval`/
  `expiresIn`) + a URL PKCE, sem login. Nenhum `user_id`/`access_token`,
  nenhum secret `TIDAL_*`.
- Camada com sessão (`tools/canary_check_busca.py`: sessão + busca +
  metadata + playback, sem baixar nada e sem imprimir token) é opcional,
  fora do caminho padrão, e pula com código 0 quando não há sessão
  definida (`TIDAL_ACCESS_TOKEN`/`TIDAL_REFRESH_TOKEN` + `TIDAL_USER_ID`
  via ambiente). Método inválido com sessão continua falhando (não é
  mascarado); token expirado é distinguido de mudança de API.
- Alerta em duas camadas, só em falha: notificação de Actions do próprio
  GitHub e e-mail SMTP opcional (`dawidd6/action-send-mail@v24`; só
  secrets de e-mail: `EMAIL_USERNAME`, `EMAIL_PASSWORD` — senha de app,
  não a senha normal — e `EMAIL_TO`).
- Mesmo desenho do canary do qobuz-dl-ultra. Testes offline com respostas
  simuladas em `tests/unit/test_canary.py`.

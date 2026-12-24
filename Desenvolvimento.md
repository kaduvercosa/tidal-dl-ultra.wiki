# Desenvolvimento

## Testes e ambiente

```sh
git clone https://github.com/kaduvercosa/tidal-dl-ultra.git
cd tidal-dl-ultra
pip install -e ".[dev]"
pytest
pytest --cov
```

`pytest --cov` aplica o piso de 80% configurado no `pyproject.toml`. Para
checagens completas de qualidade, instale `pip install -e ".[dev-full]"`;
o extra inclui pytest, Ruff, mypy e Vulture. Os testes usam
clientes/servidores falsos e não acessam a rede real. Os testes de API v2
e de vídeos também usam fixtures sintéticas. Consulte os workflows
`.github/workflows/` para os comandos de CI (Linux Python 3.10–3.15 no
`tests.yml`; Windows Python 3.10/3.13 no
`tests-crossplatform.yml` em PR/push, e macOS **só semanal/manual**
(os jobs macOS saíram do CI de PR em 2026-12-22, pois ficavam na fila
do GitHub e cancelavam sem rodar), com modelo sincronizado em
`docs/ci-colavel/`) e [[Python]] para a matriz e as
regras de lint/tipos. Instalação editável (master) está em
[[Instalação]]; o vigia sem conta, em [[Canary]].

## Organização do código

O código fica sob `tidal_dl/`, separado por domínio: `api`, `apple`,
`auxiliares`, `biblioteca`, `cli`, `configuracao`, `downloads`, `letras`,
`nucleo`, `playlists`, `rede`, `tags` e `ui`.
`docs/ESTRUTURA_PACOTES.md` descreve os pacotes. Os testes correspondentes
ficam em `tests/unit/`; os guias de engenharia ficam em `docs/`.

Letras, tags, nomes de biblioteca, UI e configuração usam o ultra-core,
com a faixa de dependência definida no `pyproject.toml`. Alterações de
comportamento devem incluir testes offline. Não inclua tokens, client
secrets ou dados privados nos testes, issues ou repositório.

## API v2 experimental

O cliente `TidalAPIV2` lê recursos JSON:API e metadados de gênero. O
fluxo normal de busca, catálogo e playback continua na API v1.
`dl --api-v2-download` testa o manifesto v2 em uma única URL de faixa.
Requer app OAuth com acesso `THIRD_PARTY` e permissões aceitas pela
Tidal; um escopo `playback` sozinho não garante o tier. Manifesto DRM não
é baixado. Álbuns, playlists e filas não são aceitos por esse modo.

Testes locais e smoke test estão descritos em
[docs/TIDAL_API_V2.md](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/TIDAL_API_V2.md).
O smoke test usa conta real e consultas de catálogo GET. Download v2 real
depende do acesso concedido pela Tidal; não é o caminho padrão.

## Validação e documentação

```sh
python -m compileall -q tidal_dl tests
pytest -q
ruff check .
ruff format --check .
```

## CI, Ruff unificado e Dependabot (master, sem lançamento)

- **Ruff num só workflow:** `.github/workflows/ruff.yml` é o único
  arquivo do Ruff (o antigo `ruff-autofix.yml` foi removido). O job
  `conferir` (check **Static checks**, `contents: read`) roda em
  push/PR para `main`/`master` e no disparo manual sem corrigir:
  `compileall`, `ruff check .` e `ruff format --check .` — formatação
  é portão, não só lint. O job `corrigir` (`contents: write`) só roda
  no disparo manual com `corrigir=true`: `ruff check --select I --fix`,
  `ruff check . --fix` e `ruff format .`, valida a árvore corrigida
  antes do commit automático e dispara a conferência do SHA novo.
  O modelo em `docs/ci-colavel/ruff.yml` é idêntico byte a byte ao
  ativo (como os dos 12 workflows).
- **Actions atualizadas:** `actions/checkout@v7` em todos os
  workflows (e `setup-python@v7`/`upload-artifact@v7` onde usados).
- **Labels do Dependabot:** os PRs de atualização levam `dependencies`
  + `github-actions` (Actions) ou `dependencies` + `python` (pip),
  conforme `.github/dependabot.yml`.
- **Isolamento do vigia de demora nos testes:** fixture autouse em
  `tests/conftest.py` reinicia o vigia de demora antes e depois de
  cada teste (e tira `TIDAL_DL_DEMORA`/`ULTRA_CORE_DEMORA` do ambiente
  durante o teste), para um teste não vazar quiet/Atalho/JSON nem
  limiar para o seguinte — sem isso o postfix `sem dados há Xs` sumia
  de forma intermitente sob ordem aleatória. Produção intacta.
- Estado: tudo isso está na `master`, ainda sem lançamento; o PyPI
  segue na **0.5.11**. Ver [[Home]].

O projeto é GPL-3.0-or-later e não é afiliado ao Tidal. Respeite os
termos de serviço e as leis aplicáveis. O repositório mantém o
[README](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/README.md),
o [guia de eventos](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/EVENTOS_E_HOOKS.md)
e o [guia do Atalho iOS](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/IOS_ATALHO.md).
Mudança de comando, chave de config, instalação, login, qualidade/vídeo,
inspect, `udl`, canary, faixa de Python ou desempenho atualiza
README/CHANGELOG no PR e a página correspondente desta wiki.

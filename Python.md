# Python 3.10–3.15

- Piso declarado: `requires-python = ">=3.10"`, com classifiers de 3.10 a
  3.15 no `pyproject.toml`. O a-Shell roda 3.13; 3.10 é só o piso de
  compatibilidade.
- Concorrência: `asyncio.TaskGroup` no **3.11+** (via ultra-core), caminho
  manual equivalente como reserva no **3.10** — mesmo comportamento, sem
  erro em nenhuma versão suportada. Recurso novo sempre com caminho
  equivalente no piso; código evita sintaxe/recurso acima do piso sem
  guarda.
- Matriz de CI (`.github/workflows/tests.yml`, já na master): **3.10,
  3.11, 3.12, 3.13, 3.14 e 3.15** (`actions/setup-python@v7`, instala
  `.[dev,video]`, roda `pytest --cov=tidal_dl` e sobe o JUnit XML de cada
  versão). A correção de `argparse` para 3.14/3.15 entrou no PR #109.
- Qualidade: Ruff (alvo py310, regras `E,W,F,B,I` ignorando só `E501`),
  mypy (`python_version = "3.10"`, baseline de módulos em redução),
  Vulture e piso de cobertura de 80% bloqueando no CI.
- Três fatos separados: a versão mais antiga suportada (3.10), a do
  aparelho (a-Shell, 3.13) e as da matriz de CI (3.10–3.15). Os dois
  caminhos de cada trecho dependente de versão são testados.

- Canário de Python futuro (master, sem lançamento):
  `tests-python-novo.yml` roda 3.15t (free-threaded) e 3.16-dev
  experimental só semanal/manual, sem declarar suporte novo — suporte
  continua 3.10–3.15. Workflows usam `actions/checkout@v7`.

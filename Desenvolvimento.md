# Desenvolvimento

## Rodar os testes

```bash
git clone https://github.com/kaduvercosa/tidal-dl-ultra.git
cd tidal-dl-ultra
pip install -e ".[dev]"
pytest
pytest --cov          # com o piso de cobertura de 80% do pyproject.toml
```

Os testes usam um Tidal falso (`tests/unit/fakes.py`, `scenario.py`) e **nunca tocam a rede**. A camada HTTP (`net.py`) é injetável, então a lógica é testável sem `httpx`. Para as checagens de qualidade (ruff, mypy, vulture) use `pip install -e ".[dev-full]"`.

## Estrutura

- `tidal_dl/`: o programa.
- `tests/`: suíte de testes.
- `docs/`: eventos e hooks, Atalho do iOS e a camada experimental da API v2 ([`docs/TIDAL_API_V2.md`](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/docs/TIDAL_API_V2.md)).
- [`SKILL.md`](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/SKILL.md) e [`CHANGELOG.md`](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/CHANGELOG.md).

## Núcleo compartilhado

Letras, tags, biblioteca, terminal e configuração moram no [ultra-core](https://github.com/kaduvercosa/ultra-core). O tidal-dl-ultra fixa uma faixa estreita (`ultra-core>=0.8.2,<0.9`), porque a API do núcleo ainda é 0.x.

## Aviso legal

Projeto independente, sem afiliação ao Tidal. Use apenas com a sua própria assinatura, para uso pessoal, e respeite os Termos de Serviço e as leis de direitos autorais do seu país. As credenciais de cliente OAuth embutidas são as usadas pela comunidade de ferramentas Tidal e podem ser substituídas por variáveis de ambiente. Licença: GPL-3.0.

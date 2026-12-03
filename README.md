# Mini-projet Calculatrice

Exercice de tests unitaires à partir d’une calculatrice Python en console. Cette branche met l’accent sur les tests paramétrés avec pytest pour l’addition, la soustraction, la multiplication et la division.

## Installation

```bash
git clone --branch parametrize-test https://github.com/john7440/test-python-calculatrice.git
cd test-python-calculatrice
python -m venv .venv
```

Activer l’environnement avec `source .venv/bin/activate` (Bash) ou `.\.venv\Scripts\Activate.ps1` (PowerShell), puis :

```bash
python -m pip install -r requirements.txt
python main.py
```

## Tests

```bash
python -m pytest -q
```

Les cas sont définis dans [`tests/test_operators.py`](tests/test_operators.py). Les versions de pytest et flake8 épinglées dans [`requirements.txt`](requirements.txt) sont anciennes ; leur compatibilité avec les versions Python récentes n’est pas garantie.

Exercice d’origine : [OpenClassrooms, initiation aux tests Python](https://github.com/OpenClassrooms-Student-Center/4425126-testing-python).

# helen-mossbchj-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m helen_mossbchj_kit.cli --help
```

```python
from helen_mossbchj_kit.core import HelenMossbchjTool

tool = HelenMossbchjTool()
print(tool)
```

## Layout

```
helen_mossbchj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 helen-mossbchj

# peng-yanfj-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m peng_yanfj_kit.cli --help
```

```python
from peng_yanfj_kit.core import PengYanfjTool

tool = PengYanfjTool()
print(tool)
```

## Layout

```
peng_yanfj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 peng-yanfj

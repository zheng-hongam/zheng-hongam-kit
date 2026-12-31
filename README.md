# zheng-hongam-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zheng_hongam_kit.cli --help
```

```python
from zheng_hongam_kit.core import ZhengHongamTool

tool = ZhengHongamTool()
print(tool)
```

## Layout

```
zheng_hongam_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zheng-hongam

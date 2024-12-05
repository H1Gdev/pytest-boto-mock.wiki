# Development

- [tox](https://tox.wiki/en/latest/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/tox-dev/tox)
- [flake8](https://flake8.pycqa.org/en/latest/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/PyCQA/flake8)
- [pytest](https://docs.pytest.org/en/stable/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest)

## flake8

### [ignore](https://flake8.pycqa.org/en/latest/user/violations.html#ignoring-violations-with-flake8)

- Extending the Default Ignore List
  ```ini
  extend-ignore=E1,E23
  ```
- Overriding the Default Ignore List
  ```ini
  ignore=E1,E23,W503
  ```
- Check the Default Ignore List
  ```shell
  flake8 --help
  ```
  ```shell
  (Default: E121,E123,E126,E226,E24,E704,W503,W504)
  ```

# Setup

```bash
pip install tox
pip install pytest-only
```

# [Shields.io](https://shields.io/)

- [PyPI - Version](https://shields.io/badges/py-pi-version)
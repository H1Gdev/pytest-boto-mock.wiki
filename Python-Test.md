# pytest

- [pytest](https://docs.pytest.org/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest)
    [![Latest Version](https://img.shields.io/pypi/v/pytest.svg)](https://pypi.org/project/pytest/)

## Points

### Options

- `--fixtures`
- `--collect-only`

### [Indirect parametrization](https://docs.pytest.org/en/stable/example/parametrize.html#indirect-parametrization)

```python
@pytest.fixture
def fixt(request):
    if hasattr(request, 'param'):
        # Indirect
        return request.param
    else:
        # or not
        return 3


@pytest.mark.parametrize('fixt', [0, 1, 2], indirect=True)
def test_indirect(fixt):
    assert fixt < 3


def test_not_indirect(fixt):
    assert fixt == 3
```

## [Plugin](https://docs.pytest.org/en/stable/reference/plugin_list.html)

### Environment

- pytest-env
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-env)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-env.svg)](https://pypi.org/project/pytest-env/)

### Mark

- pytest-only
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/theY4Kman/pytest-only)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-only.svg)](https://pypi.org/project/pytest-only/)

### Mock

- [pytest-mock](https://pytest-mock.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-mock)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-mock.svg)](https://pypi.org/project/pytest-mock/)
- pytest-boto-mock
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/H1Gdev/pytest-boto-mock)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-boto-mock.svg)](https://pypi.org/project/pytest-boto-mock/)
- [requests-mock](#requests-mock)

### Process

- pytest-forked
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-forked)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-forked.svg)](https://pypi.org/project/pytest-forked/)
- [pytest-xdist](https://pytest-xdist.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-xdist)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-xdist.svg)](https://pypi.org/project/pytest-xdist/)

### Report

- [pytest-cov](https://pytest-cov.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-cov)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-cov.svg)](https://pypi.org/project/pytest-cov/)
- [pytest-html](https://pytest-html.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest-html)
    [![Latest Version](https://img.shields.io/pypi/v/pytest-html.svg)](https://pypi.org/project/pytest-html/)

# requests-mock

- [requests-mock](https://requests-mock.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/jamielennox/requests-mock)
    [![Latest Version](https://img.shields.io/pypi/v/requests-mock.svg)](https://pypi.org/project/requests-mock/)
- [Requests](https://requests.readthedocs.io/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/psf/requests)
    [![Latest Version](https://img.shields.io/pypi/v/requests.svg)](https://pypi.org/project/requests/)

## Usage

- [pytest](https://requests-mock.readthedocs.io/en/latest/pytest.html)
- [Matching](https://requests-mock.readthedocs.io/en/latest/matching.html)
- [Methods](https://requests-mock.readthedocs.io/en/latest/mocker.html#methods)
  ```python
  requests_mock.get('http://test.com')
  requests_mock.request('GET', 'http://test.com')
  ```
- [Response](https://requests-mock.readthedocs.io/en/latest/response.html)
  - [function](https://github.com/jamielennox/requests-mock/issues/241)
    - [source](https://github.com/jamielennox/requests-mock/blob/1.12.1/requests_mock/response.py#L248)
      ```python
      from urllib.parse import parse_qs

      def _callback(request, context, *args, **kwargs):
          # Implementation
      ```
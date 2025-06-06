# Boto3 - AWS SDK for Python

- [Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/boto/boto3)
    [![Latest](https://img.shields.io/pypi/v/boto3)](https://pypi.org/project/boto3/)
- botocore
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/boto/botocore)
    [![Latest](https://img.shields.io/pypi/v/botocore)](https://pypi.org/project/botocore/)

## [Features](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/index.html#sdk-features)

### [Clients](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/clients.html) - low-level interface

```python
client = boto3.client('s3')
```
- [botocore.client.BaseClient](https://github.com/boto/botocore/blob/develop/botocore/client.py)

### [Resources](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/resources.html) - resource interface

```python
resource = boto3.resource('s3')

client = resource.meta.client
```
- will not add new features.(maintenance)

### [Session](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/session.html)

```python
# Default session (from profile)
client = boto3.client('s3')
resource = boto3.resource('s3')
```
```python
# Custom session
session = boto3.session.Session()

client = session.client('s3')
resource = session.resource('s3')
```
- [boto3.session.Session](https://github.com/boto/boto3/blob/develop/boto3/session.py)
  - [botocore.session.Session](https://github.com/boto/botocore/blob/develop/botocore/session.py)

## Stub

### [Stubber](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/stubber.html)

#### function call

```python
from botocore.stub import Stubber, ANY

client = boto3.client('s3')
stubber = Stubber(client)

expected_params = {'Bucket': ANY}
stubber.add_response('list_objects', response, expected_params)
stubber.activate()

# Stub is activated.

stubber.deactivate()
```

#### `with` statement

```python
from botocore.stub import Stubber, ANY

client = boto3.client('s3')

with Stubber(client) as stubber:
    # Stub is activated.
    expected_params = {'Bucket': ANY}
    stubber.add_response('list_objects', response, expected_params)
```

```python
from botocore.stub import Stubber, ANY

client = boto3.client('s3')
stubber = Stubber(client)

with stubber:
    # Stub is activated.
    expected_params = {'Bucket': ANY}
    stubber.add_response('list_objects', response, expected_params)
```

## Development

- [tox](https://tox.wiki/en/latest/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/tox-dev/tox)
    [![Latest](https://img.shields.io/pypi/v/tox)](https://pypi.org/project/tox/)
- [flake8](https://flake8.pycqa.org/en/latest/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/PyCQA/flake8)
    [![Latest](https://img.shields.io/pypi/v/flake8)](https://pypi.org/project/flake8/)
- [Ruff](https://docs.astral.sh/ruff/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/astral-sh/ruff)
    [![Latest](https://img.shields.io/pypi/v/ruff)](https://pypi.org/project/ruff/)
- [pytest](https://docs.pytest.org/en/stable/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/pytest-dev/pytest)
    [![Latest](https://img.shields.io/pypi/v/pytest)](https://pypi.org/project/pytest/)

### flake8

#### [ignore](https://flake8.pycqa.org/en/latest/user/violations.html#ignoring-violations-with-flake8)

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

## Setup

```bash
pip install tox
pip install pytest-only
```

## [Shields.io](https://shields.io/)

- PyPI
  - [PyPI - Version](https://shields.io/badges/py-pi-version)
  - [PyPI - License](https://shields.io/badges/py-pi-license)

## Mock

- [Moto](https://docs.getmoto.org/)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/getmoto/moto)
    [![Latest](https://img.shields.io/pypi/v/moto)](https://pypi.org/project/moto/)

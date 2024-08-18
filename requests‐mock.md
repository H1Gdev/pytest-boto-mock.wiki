# requests-mock

- [requests-mock](https://github.com/jamielennox/requests-mock)
  - [documentation](https://requests-mock.readthedocs.io/)
  - [![Latest Version](https://img.shields.io/pypi/v/requests-mock.svg)](https://pypi.org/project/requests-mock/)
- [requests](https://github.com/psf/requests)
  - [documentation](https://requests.readthedocs.io/)
  - [![Latest Version](https://img.shields.io/pypi/v/requests.svg)](https://pypi.org/project/requests/)

## Usage

- [pytest](https://requests-mock.readthedocs.io/en/latest/pytest.html)
- [Matching](https://requests-mock.readthedocs.io/en/latest/matching.html)
- [Methods](https://requests-mock.readthedocs.io/en/latest/mocker.html#methods)
- [Response](https://requests-mock.readthedocs.io/en/latest/response.html)
  - [function](https://github.com/jamielennox/requests-mock/issues/241)
    - [source](https://github.com/jamielennox/requests-mock/blob/1.12.1/requests_mock/response.py#L248)
      ```python
      from urllib.parse import parse_qs

      def _callback(request, context, *args, **kwargs):
          # Implementation
      ```
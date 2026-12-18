# `date` and `time`

## [datetime](https://docs.python.org/library/datetime.html)

```python
import datetime

# [Aware]
# - recommended
# - has timezone data in tzinfo.
datetime.datetime.now(datetime.timezone.utc)
# datetime.datetime(2026, 8, 7, 2, 52, 40, 6500, tzinfo=datetime.timezone.utc)
# 2026-08-07 02:52:40.006500+00:00

# [Naive]
datetime.datetime.now()
# datetime.datetime(2026, 8, 7, 11, 52, 40, 6500)
# 2026-08-07 11:52:40.006500


# Naive to Aware
datetime.datetime.now().astimezone()
# datetime.datetime(2026, 8, 7, 11, 52, 40, 6500, tzinfo=datetime.timezone(datetime.timedelta(seconds=32400), 'JST'))
# 2026-08-07 11:52:40.006500+09:00

datetime.datetime.now().astimezone(datetime.timezone.utc)
# datetime.datetime(2026, 8, 7, 2, 52, 40, 6500, tzinfo=datetime.timezone.utc)
# 2026-08-07 02:52:40.006500+00:00
```

# Exception

```python
a = RuntimeError # class
b = RuntimeError() # instance

issubclass(a, Exception) # True
isinstance(b, Exception) # True

# Raising an instance.
raise RuntimeError() 
raise RuntimeError # Calls RuntimeError() implicitly.
```

# command line

```python
import argparse


def execute(a, b, c):
    pass


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('arg0', help='Argument 0')
    parser.add_argument('arg1', help='Argument 1')
    parser.add_argument('--option0', help='Option 0')
    args = parser.parse_args()

    execute(args.arg0, args.arg1, args.option0)


if __name__ == '__main__':
    main()
```

- [argparse](https://docs.python.org/3/library/argparse.html)
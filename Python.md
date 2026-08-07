# Command line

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
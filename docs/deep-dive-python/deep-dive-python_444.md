# File: spacy/util.py
@contextmanager
def working_dir(path: Union[str, Path]) -> Iterator[Path]:
"""Change current working directory and returns to previous on exit.
path (str / Path): The directory to navigate to.
YIELDS (Path): The absolute path to the current working directory. This
should be used if the block needs to perform actions within
the working directory, to prevent mismatches with relative paths.
"""
prev_cwd = Path.cwd()
current = Path(path).resolve()
os.chdir(str(current))
try:
yield current
finally:
os.chdir(str(prev_cwd))
```

The context manager is used to change the working directory during the execution context of the `working_dir` context manager.

The below snippet from *Airflow* defines a context manager that patches the environment variables and switches it back when the context block exits:

```

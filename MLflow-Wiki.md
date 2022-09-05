Welcome to the mlflow wiki!

## Useful commands

### Testing

```bash

# Run tests in a specific file
pytest /path/to/file.py

# Run a specific test in a specific file
pytest /path/to/file.py -k test_foo_bar
```


### Linting

```bash
# Run pylint on updated files
pylint $(git diff --name-only)
```
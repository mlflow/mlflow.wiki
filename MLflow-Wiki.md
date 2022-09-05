Welcome to the mlflow wiki!

## Useful commands

### Testing

```bash

# Run tests in a specific file
pytest /path/to/file.py

# Run a specific test in a specific file
pytest /path/to/file.py -k test_foo_bar
```


### Linting & Formatting

```bash
# Format updated files
black $(git diff --name-only)

# Lint updated files
pylint $(git diff --name-only)
```
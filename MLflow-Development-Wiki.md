Welcome to the mlflow wiki!

## Useful commands

### Git

```bash
# Skip git commit hooks
git commit --no-verify -s -m "commit message"
```

### PIP

```bash
# Install merged version of PR 123
pip install git+https://github.com/mlflow/mlflow.git@refs/pull/123/merge

# Install unmerged version of PR 123
pip install git+https://github.com/mlflow/mlflow.git@refs/pull/123/head
```

### UI

```bash
# Launch MLflow UI in mlflow==1.x.y without checking out v1.x.y branch.
docker run --rm -w /mlflow -v $(pwd)/mlruns:/mlflow/mlruns -p 5000:5000 python:3.8 bash -c 'pip install mlflow && mlflow server --host 0.0.0.0 --gunicorn-opts "--log-level debug"'

# Launch dev tracking server and UI (equivalent to running `mlflow server` and `yarn start`).
# MLFLOW_TRACKING_URI environment variable is automatically read if it's defined.
./dev/run-dev-server.sh
```

### R

```bash
# Run R in interactive mode. Useful when testing R code.
docker run --rm -it rocker/r-ver
```

### Testing

```bash
# Run tests in /path/to/file.py.
pytest /path/to/file.py

# Run tests that match `test_foo_bar` in /path/to/file.py.
pytest /path/to/file.py -k test_foo_bar

# Disable output capturing.
pytest ... -s
```

### Linting & Formatting

```bash
# Format updated files.
black $(git diff --name-only)

# Lint updated files.
pylint $(git diff --name-only)
```


### Debugging issues

The `condaforge/miniforge3` image is useful when debugging errors without polluting the local environment:

```
docker run -it --rm -w /mlflow -v $(pwd):/mlflow condaforge/miniforge3
```

```
# Run a.py with the latest version of MLflow.
docker run --rm -w /mlflow -v $(pwd)/a.py:/mlflow/a.py python:3.8 bash -c "pip install mlflow && python a.py"
```
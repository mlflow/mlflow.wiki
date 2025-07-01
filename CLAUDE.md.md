This page stores `CLAUDE.md` files useful for developing with Claude Code. Feel free to add or update.

## `mlflow/CLAUDE.md`

```
# CLAUDE.md

## Product Overview

MLflow is an open-source platform, purpose-built to assist machine learning practitioners and teams in handling the complexities of the machine learning process. MLflow focuses on the full lifecycle for machine learning projects, ensuring that each phase is manageable, traceable, and reproducible.

The core components of MLflow are:

- Experiment Tracking: A set of APIs to log models, params, and results in ML experiments and compare them using an interactive UI.
- Model Packaging: A standard format for packaging a model and its metadata, such as dependency versions, ensuring reliable deployment and strong reproducibility.
- Model / Prompt Registry: A centralized model store, set of APIs, and UI, to collaboratively manage the full lifecycle of MLflow Models and Prompts.
- Serving: Tools for seamless model deployment to batch and real-time scoring on platforms like Docker, Kubernetes, Azure ML, and AWS SageMaker.
- Evaluation: A suite of automated model evaluation tools, seamlessly integrated with experiment tracking to record model performance and visually compare results across multiple models.
- Observability: Tracing integrations with various GenAI libraries and a Python SDK for manual instrumentation, offering smoother debugging experience and supporting online monitoring.

## Tech Stack

* Mainly written in Python (>= 3.10)
* UI components: React/TypeScript
* Tracking server: Flask and Uvicorn, protobuf for communication between the tracking server and the client.
* Model serving server: FastAPI and Uvicorn
* Tracing: OpenTelemetry

## Architecture Overview

### Core Components
- **mlflow/tracking/** - Experiment and run management, fluent API
- **mlflow/entities/** - Python data classes for MLflow entities, such as experiments, runs, traces, etc.
- **mlflow/models/** - Model packaging, serving, and registry, and evaluation for traditional ML / deep learning frameworks.
- **mlflow/genai/** - GenAI integration, such as LLM evaluation, prompt optimization, etc.
- **mlflow/data/** - Dataset management and lineage
- **mlflow/tracing/** - LLM observability and tracing
- **mlflow/evaluation/** - Model evaluation framework
- **mlflow/server/** - REST API, GraphQL, and React UI
- **mlflow/store/** - Abstract storage layer with multiple backends
- **mlflow/dev/** - Development utilities, such as proto generation script.

### ML Framework Integrations (Flavors)
MLflow supports a lot of frameworks through "flavors" in dedicated directories:
- **Deep Learning**: pytorch, tensorflow, keras, onnx
- **Traditional ML**: sklearn, xgboost, lightgbm, h2o
- **LLM/GenAI**: openai, anthropic, langchain, transformers, mistral
- **AutoML**: optuna, pmdarima, prophet

Each flavor defines the common set of functionalities:
* Logging a model using `mlflow.<flavor_name>.log_model`
* Loading a model using `mlflow.<flavor_name>.load_model`
* Loading a model with a unified interface using `mlflow.pyfunc.load_model`
* Autologging for training and inference with `mlflow.<flavor_name>.autolog`
  * For traditional ML / deep learning frameworks, autologging is primary for tracking training process.
  * For GenAI frameworks, autologging is primary for tracing (observability).

### UI Components
- UI components are defined in `mlflow/server/js/` using React/TypeScript.
- To build JS assets, run `cd mlflow/server/js && yarn install && yarn build`.
- To run the development server, run `cd mlflow/server/js && yarn start`.

## Databricks Integration
- MLflow is tightly integrated with Databricks products such as Managed MLflow, Model Serving, Unity Catalog, and more. When working with a code piece that is used by Databricks integration as well, be careful not to break the integration.

## Package

### Sub Packages
MLflow includes following sub packages:
- `mlflow-skinny`: A minimal version of MLflow that only includes the client-side functionality, i.e., excluding server.
- `mlflow-tracing`: A lightweight version of MLflow that only includes the tracing functionality.

### SDKs
MLflow support following language-specific SDKs:
- Python
- R
- Java
- Typescript (to be added in a month)

## Documentation
- Documentation in `docs/` using Docusaurus for user docs and Sphinx for API docs
- Refer to @mlflow/docs/README.md for more details on how to build and deploy the docs.
- The published documentation is available at https://mlflow.org/docs/latest/.

### Package Configuration

MLflow defines its package configurations in `pyproject.toml`.

## Development Commands

### Common Development Flow

1. Create a new branch for the feature or bug fix.
2. Make changes to the code.
3. Run tests with `pytest` to make sure the changes are working as expected.
4. Run `pre-commit run --all-files` to run the linting and formatting checks.
5. If needed, create a simple E2E test script and check UI to verify the changes.

### Environment Setup

Use `uv` to install the dependencies quickly.

```bash
# Create a virtual environment (if not already created)
uv venv --python 3.10
source .venv/bin/activate
# Install the package in editable mode
uv pip install -e .
# Install test dependencies
uv pip install -r requirements/test-requirements.txt
# Install lint dependencies
uv pip install -r requirements/lint-requirements.txt
```

This setup install the minimum dependencies to run MLflow and tests for core functionality. You may also want to install extra dependencies such as machine learning frameworks, if you face missing dependencies errors.

### Code Quality and Formatting

```bash
pre-commit run --all-files
```

### Testing

- Tests are organized in `tests/` directory.
- Tests are written with `pytest` and heavily use fixtures. `conftest.py` in several subdirectories contains the fixtures for the tests.
- Each flavor has corresponding tests in `tests/[flavor_name]/`
- When running tests for those flavors, refer to the @ml-package-versions.yaml file to install the correct versions of the test dependencies for the flavor.
- Running all tests with `pytest` will take hours, so you shouldn't do it. Instead, run tests for specific flavors or specific files.
- Always run tests and make sure they pass before committing.

### UI Testing
TODO: Integrate with Playwright for automated testing.

### Code Quality Standards
- Use specific type hints (avoid generic `dict`, `list`)
- Narrow try-catch blocks to operations that can actually fail
- Use specific exception types instead of `except Exception`
- Follow Google Python Style Guide for docstrings
- Prefer function-based tests over class-based tests in pytest.
```

# `mlflow/genai/evaluation/CLAUDE.md`

```
# CLAUDE.md - MLflow GenAI Evaluation

## Overview

MLflow GenAI Evaluation provides comprehensive evaluation capabilities for generative AI applications, including LLMs, RAG systems, and AI agents. It's built on top of MLflow's tracing infrastructure and integrates with the Databricks Agent Evaluation framework.

### Quick Example

```python
import mlflow
from mlflow.genai.scorers import Correctness, Safety, Guidelines

# Evaluate traces from existing experiments
traces = mlflow.search_traces(experiment_ids=["my-experiment"])
results = mlflow.genai.evaluate(
    data=traces,
    scorers=[
        Correctness(),
        Safety(),
        Guidelines(guidelines=["Do not use any profanity."])
    ]
)
```

## Architecture

### Core Components

- **`base.py`** - Main evaluation orchestration with `evaluate()`.
- **`constant.py`** - Reserved keys for Agent Evaluation expectations and constants
- **`utils.py`** - Data transformation utilities and legacy evaluation system bridge
- **`../scorers/`** - Build-in scorers and the decorator for custom scorers.
- **`../judges/`** - LLM judge APIs that can be used within scorers.

### Data Flow

1. **Data Input**: Accepts traces, DataFrames, dictionaries, or predict functions
2. **Data Transformation**: Converts input data to Agent Evaluation schema format
3. **Trace Generation**: Creates traces for predict functions that don't emit them
4. **Scoring**: Applies configured evaluators/scorers to generate assessments
5. **Assessment Storage**: Stores evaluation results as assessments within traces
6. **Results Aggregation**: Returns comprehensive evaluation results with metrics
7. **Results Display**: Displays evaluation results in the MLflow UI.

--------------------------------
[IMPORTANT NOTE] Near-future migration of the core evaluation harness to open-source MLflow code base.

Currently, 4-6 are implemented within the `databricks-agents` package. This will be ported over to
open-source MLflow code base in the near future.
--------------------------------

### Three Evaluation Modes

1. **Trace-based Evaluation**: Uses existing MLflow traces
   - Extracts inputs/outputs from trace data
   - Leverages rich trace context for evaluation
   - Supports retrieval context extraction for RAG evaluation

2. **Static Dataset Evaluation**: Uses provided inputs/outputs/expectations
   - Supports pandas DataFrame, Spark DataFrame, lists, EvaluationDataset
   - Converts data to standardized evaluation format
   - Does not require active model serving

3. **Dynamic Evaluation**: Uses predict function for on-the-fly generation
   - Automatically generates traces during prediction
   - Supports both traced and non-traced prediction functions
   - Enables real-time evaluation workflows


## Development Setup

### Dependencies

```bash
# databricks-agents package is required for GenAI evaluation before migration
uv pip install mlflow[databricks]
```


## Testing

```bash
# Run all GenAI tests
pytest tests/genai

# Run specific test files
pytest tests/genai/evaluate/test_evaluation.py
pytest tests/genai/scorers
```

### Test Structure

- **Mocked Dependencies**: Tests use `@pytest.fixture(autouse=True)` to mock Databricks authentication
- **Version Checks**: Tests conditionally skip based on databricks-agents version availability
- **Trace Validation**: Verifies correct trace generation and content
- **Multi-format Testing**: Tests all supported data input formats

## Documentation

Since GenAI evaluation is not fully open-sourced yet, the OSS MLflow documentation does not cover it. For the time being, refer to Databricks documentation for the features and detailed examples about GenAI evaluation: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/


## Debugging

### Common Issues

1. **"databricks-agents not found"**: Install with `uv pip install databricks-agents>=1.0.0`
2. **"Not running on Databricks"**: Evaluation requires Databricks tracking URI. Tests should mock tracking URI to 'databricks'.

## FAQ

**Q. Why does GenAI evaluation require Databricks?**
A. GenAI evaluation uses the Databricks Agent Evaluation framework for advanced LLM evaluation capabilities, including built-in scorers and assessment storage. This is not a hard blocker and we are actively working on porting the core evaluation harness to open-source MLflow code base.

**Q. What is the difference between `scorers` and `judges`?**
A. `scorers` are the classes that perform the actual scoring during `mlflow.genai.evaluate()` API execution. They must have a general and standard interface `(inputs, outputs, expectations, trace) -> score` (or subset of inputs). On the other hand, `judges` are more primitive functions that takes minimum required inputs such as request string. In a nutshell, `scorers` are high-level abstraction that connect judges and any other scoring logic with MLflow's evaluation framework.
```

## `mlflow/tracing/CLAUDE.md`

```
# CLAUDE.md - MLflow Tracing

## Overview

MLflow Tracing provides observability for GenAI applications and traditional ML workflows. It's built on OpenTelemetry and integrates seamlessly with MLflow's experiment tracking system.

### Quick Example

```python

# Decorate a function to create a span
@mlflow.trace
def my_function():
    ...

# Can also use a context manager to create a span
with mlflow.start_span("my_span"):
   ...

# Auto-tracing for LLM providers and GenAI frameworks.
mlflow.openai.autolog()
```

## Architecture

### Data Models

- Refer to @docs/genai/tracing/data-model.mdx for the basic data models for tracing.
- The Python data classes are defined in `mlflow/entities` directory.
- The protobuf definitions are defined in `mlflow/protos/service.proto` and `mlflow/protos/assessments.proto`.
- MLflow spans are **OpenTelemetry Compatible**, i.e., they can be exported to many backends that support OTLP.

------
[Note] V2 and V3 schemas

Trace format has been updated to V3 schema since MLflow 3.0. It includes major changes in the span schema (to be compatible with OTLP) and rename of some trace info fields, such as request_id -> trace_id. The Python data models are kept backward compatible with V2 schema.
------

A few other important notes that are not covered in the user-facing documentation:
- In MLflow tracking server, `TraceInfo` is stored in the backend store (e.g., a relational table with SQLAlchemy) and `TraceData` is stored in the artifact store (e.g., S3), because of the size of the data.
- MLflow's `Span` and `LiveSpan` are wrappers around OTel's `Span` object. They provide similar interfaces as OTel spans, but provides more convenient and flexible interfaces for GenAI/LLM use cases, such as span types, inputs, outputs, etc.


### Core Code Components
- **`fluent.py`** - Public API (`@mlflow.trace`, `start_span()`, `get_last_active_trace_id()`)
- **`client.py`** - Lower-level TracingClient for programmatic access
- **`provider.py`** - Global tracer provider management and routing
- **`trace_manager.py`** - In-memory trace manager that aggregates spans into traces and manages trace lifecycle during trace generation.
- **`assessments.py`** - Feedback tracking APIs for GenAI applications, such as `mlflow.log_feedback`.
- **`processor/`** - Span processors for different export backends
- **`export/`** - Export mechanisms for various destinations
- **`display/`** - Handling in-line trace display in Jupyter/Databricks notebooks.

### Data Flow

1. User instruments code with automatic tracing (`mlflow.<flavor>.autolog`) and/or manual tracing (`@mlflow.trace` or `mlflow.start_span()`).
2. When the user-instrumented code is executed, OpenTelemetry tracer generates a span.
3. MLflow wraps the span with `LiveSpan` object.
4. OTel SDK triggers the `on_start` callback of span processor. Different span processors have different implementations of this callback, but typically they construct the initial `TraceInfo` object with basic metadata.
5. The `TraceInfo` and the root span are registered in the trace manager.
6. In-memory trace_manager aggregates any child spans until the trace is completed.
7. Once the root span is ended, the span processor's `on_end` callback is triggered for the trace. Indeed, OTel SDK triggers span processor when every span is ended, but we skip non-root spans because MLflow backend expects traces to be logged as a whole.
8. Subsequently, OTel triggers the `on_end` callback of span exporter. It pops out the whole trace from the trace manager and sends it to configured destinations (MLflow experiments, OTLP, Databricks).

### Lineage Support

Traces are associated with various entities in MLflow.

- **Experiments**: Traces are by default associated with MLflow experiments.
- **Runs**: Traces can link to MLflow run **only if** they are generated under an active MLflow run. The association is not mandatory.
- **LoggedModels**: Traces can be linked to a LoggedModel object, when it is explicitly set as an active model.
- **PromptVersions**: Traces can be linked to a PromptVersion object.
- **Evaluation**: Traces are foundation of GenAI evaluation feature defined in `mlflow/genai`. Refer to @mlflow/genai/CLAUDE.md for more details.

Most of the links are implemented as tags or request metadata, except experiment association that has a top-level field in the `TraceInfo` object.

## Design Principles

- **Simplicity**: MLflow tracing is designed to be simple and easy to use. We should not provide more than what is necessary and complex configuration knobs. Auto-tracing is a good example of this principle.
- **Performance**: MLflow tracing is designed to be performant and scalable. Tracing should not introduce visible overhead to the user's application.
- **Safety**: Tracing-related logic should not interrupt the user's application. Exceptions should be handled gracefully.
- **Modularity**: Tracing architecture is designed to be modular and extensible. For example, processors and exporters allow supporting different destinations without branching the core logic.

## Development Setup

Tracing doesn't require additional setup beyond the normal MLflow development setup, unless you are working on auto-tracing integrations. Refer to `@ml-package-versions.yaml` to install the correct versions of dependencies for auto-tracing integrations.

## Testing

### Running Tracing Tests

```bash
# Run main tracing tests
pytest tests/tracing/

# Run auto-tracing tests (e.g., OpenAI)
pytest tests/openai/test_openai_autolog.py

# Run entity tests
pytest tests/entities/test_trace_info.py

# Run backend tests (e.g., SQLAlchemyStore)
pytest tests/stores/tracking/test_sqlalchemy_store.py -k trace

# Test with debug logging enabled
pytest tests/tracing/ --log-level debug
```

### Debug Tips
```python
# Enable debug logging
import logging
logging.getLogger("mlflow.tracing").setLevel(logging.DEBUG)

# Check if the trace exporter is properly configured
from mlflow.tracing.provider import _get_trace_exporter
print(_get_trace_exporter())
```

Adding `print()` statements in the data flow is a naive but effective way to debug tracing issues.

### Common Pitfalls
- `mlflow/tracing/conftest.py` defines many fixtures and some of them are automatically used by pytest. They may add implicit side effects that are not obvious.
- Tracing includes several global states such as traces stored in the trace manager, global active span context, tracer provider, etc. If you don't refresh the state, it may cause confusing side effects between test cases. Most of the states are reset by fixtures defined in `conftest.py`, but when you add new state, make sure to reset it in the test case.
- For auto-tracing integrations, the root cause of an issue can be in the integrated library, not in MLflow. When you see an issue that only happens in the latest version of the library, visit the library's release note and check if there is a known issue or breaking change.


## Documentation

Tracing documentation is written in the `docs/genai/tracing/` directory.

## FAQ

Q. Why do we separate Trace Info and Trace Data? Can we simply add their fields to the Trace class?
A. To enable loading metadata and actual spans separately. The tree of spans can be huge (> 100 MB), especially for LLM use cases where the full prompt, retrieved documents, generated text, are recorded in each span (+ their parent spans sometimes). Sometimes we want to avoid loading the full spans data, but just need metadata attached to it. For example, in Trace UI, we list the high-level information about each trace such as name, ID, tags, and only if users click a particular trace row, it shows the full span data. Having a separate data model allows this implementation without complex handling at application level.

Q. Can I add / remove a field from Span JSON schema?
A. No. Spans must be compatible with OpenTelemetry specification, so we should not add or remove a new field. If you want to add additional information, please use attributes key-value fields with a reserved key format like these.

Q. What is the difference between Tags and Request Metadata?
A. TraceInfo object contains two different key-value fields: tags and request_metadata. The difference is that tags can be mutated after the trace is created, but request metadata is immutable once set. For example, traces can be renamed after being created, so the trace name is stored as a tag. On the other hand, source run ID (an ID of MLflow Run in which the trace is created) should not be modified, so it is stored in the request_metadata field.

Q. Does MLflow logs traces asynchronously?
A. Yes. MLflow logs traces asynchronously by default, using an internal queue with background worker thread.
```
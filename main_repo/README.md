

# Databricks Submodule Test Project

This is a sample Databricks project created to test and demonstrate submodule functionality within a Databricks-compatible codebase.

## Project Purpose

The main goal of this repository is to test how to structure Databricks project to use code from a Git submodule. It highlights the challenges of using submodules in Databricks workspaces, which do not natively support submodule cloning, and provides a working example for local development.

## Folder Structure

```
databricks_submodule_test/
├── main_repo/
│   ├── .gitignore
│   ├── databricks.yml
│   ├── pyproject.toml
│   ├── README.md
│   ├── fixtures/
│   ├── resources/
│   │   └── sample_job.job.yml
│   ├── src/
│   │   ├── sample_notebook.ipynb   # Notebook that uses the submodule function
│   │   └── main_repo/
│   │       ├── __init__.py
│   │       ├── main.py
│   │       └── taxis.py
│   └── tests/
│       ├── conftest.py
│       └── sample_taxis_test.py
├── shared/                       # Submodule code (print_submodule) is cloned here locally
│   └── print_submodule/
│       └── printHello.py      # Submodule code
└── .gitmodules
```

## Example: Using the Submodule in a Notebook

The notebook [`src/sample_notebook.ipynb`](src/sample_notebook.ipynb) demonstrates how to import and use a function from the submodule. It adjusts the Python path to include the submodule folder using a relative path:

```python
import sys
import os
sys.path.append(os.path.join(os.pardir, "shared"))
from print_submodule.printHello import printHello
printHello()
```

## Notes
- When cloned locally with `git clone --recursive`, the submodule code is available and the notebook works as expected.
- In Databricks, submodules are not automatically cloned. You must manually add the submodule code to the workspace if you want to use it.


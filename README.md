# 🚀 Pytest Interactive Lab: Data Engineering Edition

A fully interactive, zero-infrastructure Python testing simulator built specifically for Data Engineering and ETL pipeline validation. 

Try it live here: **[(https://kaispace30098.github.io/pytest-training-lab-for-team/)]**

## 🧠 The Architecture (Serverless WebAssembly)

This application looks like a traditional client-server web app, but it is actually a **100% serverless, frontend-only architecture**. 



There is no Python backend, no Docker container, and no cloud compute costs. It leverages **Pyodide** (CPython compiled to WebAssembly) to download and execute a complete Python 3.11 environment—along with Pandas and Pytest—directly inside the user's web browser memory. 

**Key Technical Achievements:**
* **Zero Compute Costs:** Hosted entirely on GitHub Pages as static assets (`HTML`/`CSS`/`JS`).
* **Virtual File System:** JavaScript dynamically intercepts user input, writes it to an ephemeral WebAssembly in-memory file system, and executes real Pytest CLI commands against it.
* **Custom Pipeline Gatekeeper:** A strict JavaScript validation layer intercepts tests *before* execution to enforce actual Data Engineering best practices (e.g., preventing users from cheating by just deleting failed assertions).
* **Dependency Injection Simulation:** Secretly provisions cross-file resources (like `conftest.py`) in the background to teach advanced Pytest injection without overwhelming the UI.

## 🎯 The Curriculum

Writing tests for data pipelines is fundamentally different than testing standard software. This lab focuses entirely on the 5 core concepts required to validate massive DataFrames and prevent CI/CD pipeline crashes:

* **Level 1: Asserts - Schema Check:** Validating pipeline output structures using custom assertion error messages.
* **Level 2: Asserts - Data Quality:** Enforcing strict column boundaries and data integrity using `set().issubset()`.
* **Level 3: Fixtures - Memory Cleanup:** Preventing Out-Of-Memory (OOM) server crashes by managing RAM with `yield`, explicit `del`, and `gc.collect()` teardowns.
* **Level 4: conftest - Shared Resources:** Utilizing dependency injection to reuse expensive database connections and mock DataFrames across multiple test files.
* **Level 5: Parametrize - Batch Execution:** Eliminating fragile `for` loops in favor of `@pytest.mark.parametrize` for clean, isolated batch testing.

## 🛠️ Local Development & Usage

Because this app is entirely self-contained, no installation or environment setup is required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/pytest-training-lab-for-team.git](https://github.com/your-username/pytest-training-lab-for-team.git)

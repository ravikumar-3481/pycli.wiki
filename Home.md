<html>
<body>
<!--StartFragment--><html><head></head><body><h1>mkproject</h1><blockquote><p>A Python CLI tool for quickly scaffolding production-ready project structures for AI/ML, RAG, Backend, and Data Science projects.</p></blockquote><p><strong>Package:</strong> <code inline="">create-project-directory</code><br><strong>CLI:</strong> <code inline="">mkproject</code><br><strong>Version:</strong> <code inline="">1.1.1</code><br><strong>Python:</strong> <code inline="">3.8+</code><br><strong>License:</strong> MIT</p><hr><h2>Overview</h2><p><code inline="">mkproject</code> is a command-line project scaffolding tool designed to eliminate the repetitive work of creating folders and placeholder files for new software projects.</p><p>Instead of manually creating the same project structure every time, you can run a single command and generate a predefined structure based on your project domain.</p><p>The tool currently provides templates for:</p><ul><li><p>Standard projects</p></li><li><p>AI/ML projects</p></li><li><p>RAG applications</p></li><li><p>Backend API services</p></li><li><p>Data Science projects</p></li></ul><p>The project is implemented as a lightweight Python package with a modular template registry. The CLI resolves the requested template and creates the corresponding directories and files on disk.</p><hr><h2>Why mkproject?</h2><p>Starting a new project often involves creating the same types of directories repeatedly:</p><ul><li><p><code inline="">src/</code></p></li><li><p><code inline="">data/</code></p></li><li><p><code inline="">config/</code></p></li><li><p><code inline="">docs/</code></p></li><li><p><code inline="">tests/</code></p></li><li><p>configuration files</p></li><li><p>environment files</p></li><li><p>pipeline directories</p></li><li><p>model or API modules</p></li></ul><p><code inline="">mkproject</code> automates this initial setup so developers can spend more time building the actual application.</p><p>The generated structure is intended to provide a consistent starting point rather than force a specific implementation or framework.</p><hr><h2>Installation</h2><p>Install the latest version directly from GitHub:</p><pre><code class="language-bash">pip install git+https://github.com/ravikumar-3481/pycli.git
</code></pre><p>Verify the installation:</p><pre><code class="language-bash">mkproject --help
</code></pre><p>You can also install the repository locally in editable mode:</p><pre><code class="language-bash">git clone https://github.com/ravikumar-3481/pycli.git
cd pycli
pip install -e .
</code></pre><p>The project requires Python 3.8 or newer and currently depends on <code inline="">rich&gt;=13.0.0</code>.</p><hr><h2>Basic Usage</h2><p>The simplest usage is:</p><pre><code class="language-bash">mkproject my-project
</code></pre><p>When no template is specified, <code inline="">mkproject</code> opens an interactive menu where you can select the project type.</p><p>You can also select a template directly:</p><pre><code class="language-bash">mkproject my_ml_project -t ai_ml
</code></pre><pre><code class="language-bash">mkproject my_rag_app -t rag_based
</code></pre><pre><code class="language-bash">mkproject my_backend -t backend
</code></pre><pre><code class="language-bash">mkproject my_data_project -t data_science
</code></pre><p>The CLI also supports:</p><pre><code class="language-bash">mkproject --help
</code></pre><p>and the equivalent Python module entry point:</p><pre><code class="language-bash">python -m create_project_directory.cli
</code></pre><p>The available command syntax is:</p><pre><code class="language-text">mkproject [POSITIONAL_NAME] [-t TYPE] [-h]
</code></pre><hr><h2>Supported Templates</h2><h3><code inline="">default</code></h3><p>The default template provides the baseline project structure shared by the other templates.</p><p>It includes areas for:</p><pre><code class="language-text">.github/
config/
data/
docs/
logs/
research/
templates/
src/
.env
.env.example
.gitignore
README.md
requirements.txt
</code></pre><p>It is suitable for general Python projects where a structured starting point is required.</p><hr><h3><code inline="">ai_ml</code></h3><p>The <code inline="">ai_ml</code> template is designed for machine learning workflows.</p><p>It extends the standard structure with components for:</p><pre><code class="language-text">data ingestion
data transformation
model training
model evaluation
training pipelines
prediction pipelines
notebooks
model artifacts
MLflow configuration
</code></pre><p>Example:</p><pre><code class="language-bash">mkproject churn_prediction -t ai_ml
</code></pre><p>The template is intended for projects involving data processing, experimentation, model training, and inference.</p><hr><h3><code inline="">rag_based</code></h3><p>The <code inline="">rag_based</code> template is designed for Retrieval-Augmented Generation applications.</p><p>It provides dedicated areas for:</p><pre><code class="language-text">documents
vector stores
embeddings
document loaders
text splitting
retrievers
prompt templates
LLM providers
RAG evaluation
</code></pre><p>Example:</p><pre><code class="language-bash">mkproject company_knowledge_rag -t rag_based
</code></pre><p>The structure is intended to support the typical stages of a RAG pipeline, from document ingestion to retrieval and generation.</p><hr><h3><code inline="">backend</code></h3><p>The <code inline="">backend</code> template is designed for REST API and backend services.</p><p>Its structure includes components such as:</p><pre><code class="language-text">routes
controllers
services
schemas
database sessions
database models
middleware
tests
Dockerfile
docker-compose.yml
</code></pre><p>Example:</p><pre><code class="language-bash">mkproject user_api -t backend
</code></pre><p>The template is framework-agnostic and is intended to work as a foundation for technologies such as FastAPI, Flask, or Django.</p><hr><h3><code inline="">data_science</code></h3><p>The <code inline="">data_science</code> template is designed for analytics and exploratory data science workflows.</p><p>It includes areas for:</p><pre><code class="language-text">external data
intermediate data
EDA notebooks
feature engineering
modeling
visualizations
reports
</code></pre><p>Example:</p><pre><code class="language-bash">mkproject customer_analysis -t data_science
</code></pre><hr><h2>CLI Reference</h2><p>The CLI accepts an optional project name and a template selection.</p><h3>Project Name</h3><pre><code class="language-text">mkproject &lt;project-name&gt;
</code></pre><p>The project name becomes the root directory for the generated structure.</p><p>If no name is supplied, the CLI asks for one interactively.</p><h3>Template</h3><pre><code class="language-text">-t &lt;type&gt;
</code></pre><p>or:</p><pre><code class="language-text">--type &lt;type&gt;
</code></pre><p>Available values are:</p><pre><code class="language-text">default
ai_ml
rag_based
backend
data_science
</code></pre><hr><h2>Interactive Mode</h2><p>Running:</p><pre><code class="language-bash">mkproject
</code></pre><p>starts the interactive workflow.</p><p>The CLI asks for:</p><ol><li><p>Project name</p></li><li><p>Project template</p></li></ol><p>The template menu is generated from the registered template definitions rather than being hard-coded directly into the menu logic.</p><p>You can enter either the numeric menu selection or the template name.</p><p>For example:</p><pre><code class="language-text">1
</code></pre><p>or:</p><pre><code class="language-text">rag_based
</code></pre><p>If the input is empty, the CLI selects the <code inline="">default</code> template.</p><p>Invalid selections also fall back to the default template.</p><hr><h2>How It Works</h2><p>The core execution flow is:</p><pre><code class="language-text">User
  │
  ▼
mkproject command
  │
  ▼
Argument Parser
  │
  ├── Project name
  │
  └── Project type
        │
        ▼
Template Registry
        │
        ▼
Template File List
        │
        ▼
Project Structure Generator
        │
        ▼
Directories + Files
</code></pre><p>Internally, the CLI uses <code inline="">argparse</code> to process command-line arguments. The selected project type is resolved through the template registry, and the resulting file list is passed to the project structure generator.</p><p>The generator then:</p><ol><li><p>Creates the project root directory.</p></li><li><p>Changes into the project directory.</p></li><li><p>Iterates through the selected template's file list.</p></li><li><p>Creates directories when required.</p></li><li><p>Creates missing or empty files.</p></li><li><p>Skips existing non-empty files instead of overwriting them.</p></li><li><p>Displays progress using Rich logging.</p></li></ol><hr><h2>Safe File Handling</h2><p>One important behavior of <code inline="">mkproject</code> is that it does not blindly overwrite existing project files.</p><p>When a generated file already exists and contains data, the CLI skips it and logs a warning.</p><p>This makes it safer to run scaffolding inside an existing directory because existing non-empty files are preserved.</p><hr><h2>Project Architecture</h2><p>The repository follows a modular architecture:</p><pre><code class="language-text">pycli/
│
├── pyproject.toml
├── README.md
├── docs/
│   ├── QUICKSTART.md
│   ├── CLI_REFERENCE.md
│   ├── TEMPLATES.md
│   └── ARCHITECTURE.md
│
└── create_project_directory/
    ├── __init__.py
    ├── cli.py
    │
    └── templates/
        ├── __init__.py
        ├── common.py
        ├── ai_ml.py
        ├── rag_based.py
        ├── backend.py
        └── data_science.py
</code></pre><p>The template package contains the individual project definitions, while <code inline="">cli.py</code> handles argument parsing, interaction, and filesystem generation.</p><hr><h2>Template Registry</h2><p>Templates are registered centrally in:</p><pre><code class="language-text">create_project_directory/templates/__init__.py
</code></pre><p>The registry currently maps:</p><pre><code class="language-python">PROJECT_TEMPLATES = {
    "default": COMMON_FILES,
    "ai_ml": AI_ML_FILES,
    "rag_based": RAG_BASED_FILES,
    "backend": BACKEND_FILES,
    "data_science": DATA_SCIENCE_FILES,
}
</code></pre><p>Each template provides a list of paths that should be created.</p><p>This design makes the project easy to extend with additional project domains.</p><hr><h2>Creating a Custom Template</h2><p>One of the main extension points of <code inline="">mkproject</code> is the template system.</p><p>For example, a future <code inline="">devops</code> template could define infrastructure files such as:</p><pre><code class="language-text">terraform/
ansible/
k8s/
</code></pre><p>The general process is:</p><h3>1. Create a template module</h3><p>Add a new file under:</p><pre><code class="language-text">create_project_directory/templates/
</code></pre><p>For example:</p><pre><code class="language-text">devops.py
</code></pre><h3>2. Define the file structure</h3><p>The new module can build on the shared <code inline="">COMMON_FILES</code> structure and append domain-specific paths.</p><h3>3. Register the template</h3><p>Add the new template to:</p><pre><code class="language-text">PROJECT_TEMPLATES
PROJECT_DESCRIPTIONS
</code></pre><h3>4. Test it</h3><p>For example:</p><pre><code class="language-bash">mkproject infrastructure -t devops
</code></pre><p>The CLI obtains its available template choices from the registry, so the main CLI implementation does not need to be modified for every new template.</p><hr><h2>Windows PATH Support</h2><p>Windows users may encounter an error where the <code inline="">mkproject</code> command is not recognized after installation.</p><p>The repository includes:</p><pre><code class="language-text">fix-path.ps1
</code></pre><p>Run:</p><pre><code class="language-powershell">.\fix-path.ps1
</code></pre><p>The script locates Python's user <code inline="">Scripts</code> directory and adds it to the user's <code inline="">PATH</code> when required.</p><p>After running the script, reopen the terminal so that the updated environment is loaded.</p><hr><h2>Exit Codes</h2><p>The CLI uses the following exit codes:</p>
Code | Meaning
-- | --
0 | Successful project creation
1 | Invalid or empty project name
2 | Argument parsing error

<p>The Wiki can serve as the higher-level documentation hub while these files continue to provide detailed technical reference material.</p><hr><h2>Contributing</h2><p>Contributions are welcome.</p><p>A typical contribution workflow is:</p><pre><code class="language-text">Fork / Clone
    ↓
Create a branch
    ↓
Make changes
    ↓
Test locally
    ↓
Format / lint
    ↓
Create Pull Request
</code></pre><p>For template contributions, the architecture guide provides the recommended approach for adding new template modules.</p><hr><h2>Future Template Ideas</h2><p>The template architecture makes it possible to support additional project domains without redesigning the CLI.</p><p>Potential future templates could include:</p><pre><code class="language-text">devops
cybersecurity
web
mobile
data-engineering
computer-vision
nlp
microservices
</code></pre><p>These can follow the same registry-based architecture used by the existing templates.</p><hr><h2>License</h2><p><code inline="">mkproject</code> is distributed under the MIT License.</p><p>See the repository's <code inline="">LICENSE</code> file for the complete license text.</p><hr><h2>Repository</h2><p><strong>GitHub:</strong><br><a href="https://github.com/ravikumar-3481/pycli">https://github.com/ravikumar-3481/pycli</a></p><p><strong>Package name:</strong><br><code inline="">create-project-directory</code></p><p><strong>CLI command:</strong><br><code inline="">mkproject</code></p><hr><h2>Quick Links</h2><ul><li><p><a href="https://github.com/ravikumar-3481/pycli">Repository</a></p></li><li><p><a href="https://github.com/ravikumar-3481/pycli/blob/main/docs/QUICKSTART.md">Quick Start</a></p></li><li><p><a href="https://github.com/ravikumar-3481/pycli/blob/main/docs/CLI_REFERENCE.md">CLI Reference</a></p></li><li><p><a href="https://github.com/ravikumar-3481/pycli/blob/main/docs/TEMPLATES.md">Templates Guide</a></p></li><li><p><a href="https://github.com/ravikumar-3481/pycli/blob/main/docs/ARCHITECTURE.md">Architecture Guide</a></p></li><li><p><a href="https://github.com/ravikumar-3481/pycli/issues">Issues</a></p></li></ul><hr><blockquote><p><strong>mkproject</strong> turns repetitive project setup into a single command, giving developers a structured starting point for their next AI, ML, RAG, backend, or Data Science project.</p></blockquote></body></html><!--EndFragment-->
</body>
</html># mkproject

> A Python CLI tool for quickly scaffolding production-ready project structures for AI/ML, RAG, Backend, and Data Science projects.

**Package:** `create-project-directory`
**CLI:** `mkproject`
**Version:** `1.1.1`
**Python:** `3.8+`
**License:** MIT

---

## Overview

`mkproject` is a command-line project scaffolding tool designed to eliminate the repetitive work of creating folders and placeholder files for new software projects.

Instead of manually creating the same project structure every time, you can run a single command and generate a predefined structure based on your project domain.

The tool currently provides templates for:

* Standard projects
* AI/ML projects
* RAG applications
* Backend API services
* Data Science projects

The project is implemented as a lightweight Python package with a modular template registry. The CLI resolves the requested template and creates the corresponding directories and files on disk.

---

## Why mkproject?

Starting a new project often involves creating the same types of directories repeatedly:

* `src/`
* `data/`
* `config/`
* `docs/`
* `tests/`
* configuration files
* environment files
* pipeline directories
* model or API modules

`mkproject` automates this initial setup so developers can spend more time building the actual application.

The generated structure is intended to provide a consistent starting point rather than force a specific implementation or framework.

---

## Installation

Install the latest version directly from GitHub:

```bash
pip install git+https://github.com/ravikumar-3481/pycli.git
```

Verify the installation:

```bash
mkproject --help
```

You can also install the repository locally in editable mode:

```bash
git clone https://github.com/ravikumar-3481/pycli.git
cd pycli
pip install -e .
```

The project requires Python 3.8 or newer and currently depends on `rich>=13.0.0`.

---

## Basic Usage

The simplest usage is:

```bash
mkproject my-project
```

When no template is specified, `mkproject` opens an interactive menu where you can select the project type.

You can also select a template directly:

```bash
mkproject my_ml_project -t ai_ml
```

```bash
mkproject my_rag_app -t rag_based
```

```bash
mkproject my_backend -t backend
```

```bash
mkproject my_data_project -t data_science
```

The CLI also supports:

```bash
mkproject --help
```

and the equivalent Python module entry point:

```bash
python -m create_project_directory.cli
```

The available command syntax is:

```text
mkproject [POSITIONAL_NAME] [-t TYPE] [-h]
```

---

## Supported Templates

### `default`

The default template provides the baseline project structure shared by the other templates.

It includes areas for:

```text
.github/
config/
data/
docs/
logs/
research/
templates/
src/
.env
.env.example
.gitignore
README.md
requirements.txt
```

It is suitable for general Python projects where a structured starting point is required.

---

### `ai_ml`

The `ai_ml` template is designed for machine learning workflows.

It extends the standard structure with components for:

```text
data ingestion
data transformation
model training
model evaluation
training pipelines
prediction pipelines
notebooks
model artifacts
MLflow configuration
```

Example:

```bash
mkproject churn_prediction -t ai_ml
```

The template is intended for projects involving data processing, experimentation, model training, and inference.

---

### `rag_based`

The `rag_based` template is designed for Retrieval-Augmented Generation applications.

It provides dedicated areas for:

```text
documents
vector stores
embeddings
document loaders
text splitting
retrievers
prompt templates
LLM providers
RAG evaluation
```

Example:

```bash
mkproject company_knowledge_rag -t rag_based
```

The structure is intended to support the typical stages of a RAG pipeline, from document ingestion to retrieval and generation.

---

### `backend`

The `backend` template is designed for REST API and backend services.

Its structure includes components such as:

```text
routes
controllers
services
schemas
database sessions
database models
middleware
tests
Dockerfile
docker-compose.yml
```

Example:

```bash
mkproject user_api -t backend
```

The template is framework-agnostic and is intended to work as a foundation for technologies such as FastAPI, Flask, or Django.

---

### `data_science`

The `data_science` template is designed for analytics and exploratory data science workflows.

It includes areas for:

```text
external data
intermediate data
EDA notebooks
feature engineering
modeling
visualizations
reports
```

Example:

```bash
mkproject customer_analysis -t data_science
```

---

## CLI Reference

The CLI accepts an optional project name and a template selection.

### Project Name

```text
mkproject <project-name>
```

The project name becomes the root directory for the generated structure.

If no name is supplied, the CLI asks for one interactively.

### Template

```text
-t <type>
```

or:

```text
--type <type>
```

Available values are:

```text
default
ai_ml
rag_based
backend
data_science
```

---

## Interactive Mode

Running:

```bash
mkproject
```

starts the interactive workflow.

The CLI asks for:

1. Project name
2. Project template

The template menu is generated from the registered template definitions rather than being hard-coded directly into the menu logic.

You can enter either the numeric menu selection or the template name.

For example:

```text
1
```

or:

```text
rag_based
```

If the input is empty, the CLI selects the `default` template.

Invalid selections also fall back to the default template.

---

## How It Works

The core execution flow is:

```text
User
  │
  ▼
mkproject command
  │
  ▼
Argument Parser
  │
  ├── Project name
  │
  └── Project type
        │
        ▼
Template Registry
        │
        ▼
Template File List
        │
        ▼
Project Structure Generator
        │
        ▼
Directories + Files
```

Internally, the CLI uses `argparse` to process command-line arguments. The selected project type is resolved through the template registry, and the resulting file list is passed to the project structure generator.

The generator then:

1. Creates the project root directory.
2. Changes into the project directory.
3. Iterates through the selected template's file list.
4. Creates directories when required.
5. Creates missing or empty files.
6. Skips existing non-empty files instead of overwriting them.
7. Displays progress using Rich logging.

---

## Safe File Handling

One important behavior of `mkproject` is that it does not blindly overwrite existing project files.

When a generated file already exists and contains data, the CLI skips it and logs a warning.

This makes it safer to run scaffolding inside an existing directory because existing non-empty files are preserved.

---

## Project Architecture

The repository follows a modular architecture:

```text
pycli/
│
├── pyproject.toml
├── README.md
├── docs/
│   ├── QUICKSTART.md
│   ├── CLI_REFERENCE.md
│   ├── TEMPLATES.md
│   └── ARCHITECTURE.md
│
└── create_project_directory/
    ├── __init__.py
    ├── cli.py
    │
    └── templates/
        ├── __init__.py
        ├── common.py
        ├── ai_ml.py
        ├── rag_based.py
        ├── backend.py
        └── data_science.py
```

The template package contains the individual project definitions, while `cli.py` handles argument parsing, interaction, and filesystem generation.

---

## Template Registry

Templates are registered centrally in:

```text
create_project_directory/templates/__init__.py
```

The registry currently maps:

```python
PROJECT_TEMPLATES = {
    "default": COMMON_FILES,
    "ai_ml": AI_ML_FILES,
    "rag_based": RAG_BASED_FILES,
    "backend": BACKEND_FILES,
    "data_science": DATA_SCIENCE_FILES,
}
```

Each template provides a list of paths that should be created.

This design makes the project easy to extend with additional project domains.

---

## Creating a Custom Template

One of the main extension points of `mkproject` is the template system.

For example, a future `devops` template could define infrastructure files such as:

```text
terraform/
ansible/
k8s/
```

The general process is:

### 1. Create a template module

Add a new file under:

```text
create_project_directory/templates/
```

For example:

```text
devops.py
```

### 2. Define the file structure

The new module can build on the shared `COMMON_FILES` structure and append domain-specific paths.

### 3. Register the template

Add the new template to:

```text
PROJECT_TEMPLATES
PROJECT_DESCRIPTIONS
```

### 4. Test it

For example:

```bash
mkproject infrastructure -t devops
```

The CLI obtains its available template choices from the registry, so the main CLI implementation does not need to be modified for every new template.

---

## Windows PATH Support

Windows users may encounter an error where the `mkproject` command is not recognized after installation.

The repository includes:

```text
fix-path.ps1
```

Run:

```powershell
.\fix-path.ps1
```

The script locates Python's user `Scripts` directory and adds it to the user's `PATH` when required.

After running the script, reopen the terminal so that the updated environment is loaded.

---

## Exit Codes

The CLI uses the following exit codes:

| Code | Meaning                       |
| ---: | ----------------------------- |
|  `0` | Successful project creation   |
|  `1` | Invalid or empty project name |
|  `2` | Argument parsing error        |

---

## Development Setup

Clone the repository:

```bash
git clone https://github.com/ravikumar-3481/pycli.git
cd pycli
```

Install it in editable mode:

```bash
pip install -e .
```

For development dependencies:

```bash
pip install -e ".[dev]"
```

The development extra currently includes:

```text
pytest
black
flake8
mypy
```

---

## Documentation

The repository already contains several detailed guides:

| Document           | Purpose                                      |
| ------------------ | -------------------------------------------- |
| `QUICKSTART.md`    | Installation and first project               |
| `CLI_REFERENCE.md` | CLI arguments, flags, and exit codes         |
| `TEMPLATES.md`     | Template structures and recommended stacks   |
| `ARCHITECTURE.md`  | Internal architecture and template extension |

The Wiki can serve as the higher-level documentation hub while these files continue to provide detailed technical reference material.

---

## Contributing

Contributions are welcome.

A typical contribution workflow is:

```text
Fork / Clone
    ↓
Create a branch
    ↓
Make changes
    ↓
Test locally
    ↓
Format / lint
    ↓
Create Pull Request
```

For template contributions, the architecture guide provides the recommended approach for adding new template modules.

---

## Future Template Ideas

The template architecture makes it possible to support additional project domains without redesigning the CLI.

Potential future templates could include:

```text
devops
cybersecurity
web
mobile
data-engineering
computer-vision
nlp
microservices
```

These can follow the same registry-based architecture used by the existing templates.

---

## License

`mkproject` is distributed under the MIT License.

See the repository's `LICENSE` file for the complete license text.

---

## [Repository](https://github.com/ravikumar-3481/pycli)

**GitHub:**
https://github.com/ravikumar-3481/pycli

**Package name:**
`create-project-directory`

**CLI command:**
`mkproject`

---

## Quick Links

* [Repository](https://github.com/ravikumar-3481/pycli)
* [[Quick Start](https://github.com/ravikumar-3481/pycli/blob/main/docs/QUICKSTART.md)](https://github.com/ravikumar-3481/pycli/blob/main/docs/QUICKSTART.md)
* [[CLI Reference](https://github.com/ravikumar-3481/pycli/blob/main/docs/CLI_REFERENCE.md)](https://github.com/ravikumar-3481/pycli/blob/main/docs/CLI_REFERENCE.md)
* [[Templates Guide](https://github.com/ravikumar-3481/pycli/blob/main/docs/TEMPLATES.md)](https://github.com/ravikumar-3481/pycli/blob/main/docs/TEMPLATES.md)
* [[Architecture Guide](https://github.com/ravikumar-3481/pycli/blob/main/docs/ARCHITECTURE.md)](https://github.com/ravikumar-3481/pycli/blob/main/docs/ARCHITECTURE.md)
* [[Issues](https://github.com/ravikumar-3481/pycli/issues)](https://github.com/ravikumar-3481/pycli/issues)

---

> **mkproject** turns repetitive project setup into a single command, giving developers a structured starting point for their next AI, ML, RAG, backend, or Data Science project.
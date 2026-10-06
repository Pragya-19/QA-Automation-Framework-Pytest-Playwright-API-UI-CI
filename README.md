# QA Automation Framework – Pytest + Playwright + API + CI

[![QA Automation Tests](https://github.com/Pragya-19/QA-Automation-Framework-Pytest-Playwright-API-UI-CI/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Pragya-19/QA-Automation-Framework-Pytest-Playwright-API-UI-CI/actions/workflows/ci.yml)

A Python-based QA automation portfolio project combining:

- UI automation with Playwright
- API testing with Requests
- Pytest test execution
- Page Object Model design
- API client abstraction
- GitHub Actions CI
- lightweight AI-QA experimentation modules

This repository represents an earlier integrated automation framework created while exploring how UI, API, CI/CD and AI-assisted QA concepts can coexist in one project.

> The AI modules in this repository are prototypes for prompt generation and orchestration flow. They do not currently call a production LLM or perform autonomous AI test generation.

---

## Project Objective

The project demonstrates a layered QA automation structure where browser tests, API tests, reusable components and CI execution are maintained separately.

The main automation flow is:

```text
Test Cases
    │
    ├── UI Tests
    │      ↓
    │   Playwright
    │      ↓
    │   Page Objects
    │
    └── API Tests
           ↓
        Requests
           ↓
       API Clients

              ↓
            Pytest
              ↓
       GitHub Actions CI
```

Additional experimental modules explore requirement analysis, test-generation prompts and sequential QA orchestration.

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | Python |
| UI Automation | Playwright |
| Test Framework | Pytest |
| API Testing | Requests |
| Design Pattern | Page Object Model |
| CI/CD | GitHub Actions |
| Browser Execution | Chromium |
| AI-QA Exploration | Python prompt/orchestration prototypes |
| Version Control | Git / GitHub |

---

## Project Structure

```text
QA-Automation-Framework-Pytest-Playwright-API-UI-CI/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── ai_orchestrator/
│   └── orchestration prototype
│
├── ai_testing/
│   ├── prompt templates
│   ├── sample requirements
│   └── test-generation prompt prototype
│
├── api_clients/
│   └── reusable API interaction layer
│
├── pages/
│   └── Playwright Page Object Model classes
│
├── screenshots/
│   └── execution evidence
│
├── test-results/
│   └── test execution artifacts
│
├── tests/
│   ├── UI automation tests
│   └── API automation tests
│
├── utils/
│   └── reusable helpers
│
├── .gitignore
└── README.md
```

---

# UI Automation

The UI layer uses **Playwright with Python and Pytest**.

The framework follows the Page Object Model pattern:

```text
Pytest Test
    ↓
Page Object
    ↓
Playwright
    ↓
Web Application
```

This separation keeps browser interaction logic outside the test cases and makes locator or UI changes easier to maintain.

The UI automation demonstrates concepts such as:

- browser navigation
- element interaction
- UI validation
- positive testing
- negative testing
- reusable page objects
- headless CI execution

---

# API Automation

The API layer uses Python's `requests` library with Pytest.

API interaction logic is separated into reusable client modules instead of placing every HTTP call directly inside the tests.

Architecture:

```text
Pytest Test
    ↓
API Client
    ↓
HTTP Request
    ↓
REST API
    ↓
Response Validation
```

The project demonstrates:

- REST API requests
- HTTP status-code validation
- response-data validation
- positive and negative scenarios
- reusable API-client design
- automated regression execution

---

# Pytest

Pytest acts as the common test runner for both the UI and API layers.

This provides a single execution approach for the framework:

```bash
pytest
```

or:

```bash
python -m pytest -v
```

The CI pipeline also executes the test suite using Pytest.

---

# GitHub Actions CI/CD

The project contains a GitHub Actions workflow at:

```text
.github/workflows/ci.yml
```

The pipeline currently:

```text
Push / Pull Request
        ↓
GitHub Actions
        ↓
Ubuntu Runner
        ↓
Python 3.10
        ↓
Install Pytest + Requests + Playwright
        ↓
Install Chromium
        ↓
Execute Test Suite
        ↓
Pass / Fail
```

Current CI setup includes:

- repository checkout
- Python environment setup
- dependency installation
- Playwright browser installation
- headless Chromium execution
- Pytest regression execution

---

## CI Workflow

The workflow uses:

```yaml
python-version: "3.10"
```

and installs the required test dependencies directly in the CI environment:

```bash
pip install pytest requests playwright pytest-playwright
python -m playwright install --with-deps chromium
```

The test suite is then executed using:

```bash
PYTHONPATH=. pytest
```

---

# AI-QA Experimentation

The repository also contains two small experimental areas created while exploring AI-assisted QA concepts.

These modules are intentionally lightweight and should be viewed as **prototypes**, not as a production GenAI testing platform.

---

## Requirement-to-Prompt Prototype

The module under:

```text
ai_testing/
```

reads a sample requirement and converts it into a structured test-generation prompt.

Conceptual flow:

```text
Requirement File
      ↓
Prompt Template
      ↓
Formatted QA Prompt
      ↓
Console Output
```

Example execution:

```bash
python ai_testing/generate_test_cases.py
```

The current implementation generates the **prompt itself**.

It does not currently send that prompt to GPT, Claude, Gemini or another LLM.

This module demonstrates the first stage of an AI-assisted test-generation workflow:

```text
Requirement
    ↓
Structured Prompt
    ↓
Future LLM Integration
```

---

## QA Orchestration Prototype

The module under:

```text
ai_orchestrator/
```

demonstrates a simple sequential QA workflow.

Conceptually:

```text
Requirement
    ↓
Story Analyzer
    ↓
Test Generator
    ↓
Review Step
    ↓
Final Status
```

The Python orchestrator coordinates the individual functions in sequence.

Example execution:

```bash
python ai_orchestrator/orchestrator.py
```

This is a **workflow/orchestration prototype** rather than a production multi-agent autonomous system.

It demonstrates the architectural idea of separating QA responsibilities into individual processing stages.

---

# Combined Architecture

```mermaid
flowchart TD

    A[Test Requirement]

    A --> B[UI Automation]
    A --> C[API Automation]
    A --> D[AI-QA Experimentation]

    B --> E[Pytest]
    C --> E

    B --> B1[Playwright]
    B1 --> B2[Page Object Model]

    C --> C1[Requests]
    C1 --> C2[API Client Layer]

    D --> D1[Requirement Prompt Generator]
    D --> D2[QA Orchestration Prototype]

    D1 --> D3[Structured Prompt]
    D2 --> D4[Analyze → Generate → Review]

    E --> F[GitHub Actions CI]

    F --> G[Install Dependencies]
    G --> H[Install Chromium]
    H --> I[Run Regression Suite]
    I --> J[Pass / Fail]
```

---

# Running the Framework Locally

## 1. Clone the repository

```bash
git clone https://github.com/Pragya-19/QA-Automation-Framework-Pytest-Playwright-API-UI-CI.git
```

```bash
cd QA-Automation-Framework-Pytest-Playwright-API-UI-CI
```

---

## 2. Create a virtual environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python -m venv venv
source venv/bin/activate
```

---

## 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install pytest requests playwright pytest-playwright
```

Install Chromium:

```bash
python -m playwright install chromium
```

---

## 4. Run the test suite

```bash
python -m pytest -v
```

---

## 5. Run the AI-QA prototype modules

Prompt-generation prototype:

```bash
python ai_testing/generate_test_cases.py
```

QA orchestration prototype:

```bash
python ai_orchestrator/orchestrator.py
```

---

# Execution Evidence

Execution screenshots and artifacts are maintained in:

```text
screenshots/
test-results/
```

GitHub Actions provides additional CI execution evidence through the repository's **Actions** tab.

---

# QA Concepts Demonstrated

The project demonstrates practical experience with:

- Python test automation
- Pytest
- Playwright
- browser automation
- REST API testing
- Requests
- Page Object Model
- API abstraction
- positive testing
- negative testing
- response validation
- reusable test components
- headless browser execution
- CI/CD
- GitHub Actions
- test-suite organization
- requirement-driven QA thinking
- prompt engineering concepts
- QA workflow orchestration concepts

---

# Scope and Limitations

This is a QA automation **portfolio and learning project**.

The primary implemented capability is automated UI and API testing using Pytest.

The AI-related modules are exploratory prototypes.

The repository does **not** claim to provide:

- production LLM integration
- autonomous AI agents
- live LLM-based test generation
- semantic test-case review
- LLM-as-a-Judge
- RAG evaluation
- self-healing automation
- production-scale AI orchestration

Those topics are better demonstrated through dedicated AI/GenAI testing projects.

---

# Key Learning

This project was useful in exploring how different QA layers can be organized together:

```text
UI Automation
      +
API Automation
      +
Reusable Framework Design
      +
CI/CD
      +
Early AI-QA Experimentation
```

It also helped demonstrate the distinction between:

```text
Traditional deterministic automation
```

and:

```text
AI-assisted QA workflows
```

where prompts, model outputs, evaluation methods and review stages introduce additional testing considerations.

---

# Portfolio Positioning

This repository represents an integrated **Python/Pytest automation framework** combining UI testing, API testing and CI/CD, alongside early AI-QA experimentation.

More specialized repositories in the portfolio demonstrate deeper coverage of:

- Playwright with TypeScript
- Cucumber BDD
- Selenium with Java
- Postman / Newman API automation
- MySQL database testing
- chatbot validation
- NLP testing
- AI-assisted Playwright workflows

---

## Author

**Pragya Kapil**

QA Automation | SDET | Playwright | API Testing | AI QA

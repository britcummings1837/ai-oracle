# ai-oracle

A comprehensive framework designed for orchestrating Large Language Models (LLMs), defining system standards, and executing high-throughput workload benchmarks. `ai-oracle` provides the necessary tools for developers and researchers to define system contexts, manage model interactions, implement detailed metrics, and evaluate performance in sophisticated ML environments.

## ✨ Features

*   **LLM Orchestration:** Efficiently manage and control interactions with various LLMs, featuring dedicated API clients and pluggable preset architectures.
*   **Workload Benchmarking:** Execute high-throughput stress tests using specialized benchmarks (e.g., weight streaming, NCLT) to evaluate model performance under heavy load.
*   **System Standards Management:** Define cohesive system standards and project requirements for consistent and reproducible LLM workflows.
*   **Customizability and Evaluation:** Utilize advanced modules for detailed data processing, flexible prompt graph design, and comprehensive result evaluation via statistical methods (e.g., Gaussian KDE).
*   **Modular Architecture:** A highly modular framework built around core components for easy extension, testing, and maintenance of complex ML systems.
*   **Monitoring and Interfaces:** Include services for monitoring system metrics, managing API integrations, and providing functional interfaces (including potential GUI components).

## 🚀 Getting Started

### Prerequisites

*   Python 3.x environment.
*   The required dependencies specified in `pyproject.toml`.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/britcummings1837/ai-oracle.git
    cd ai-oracle
    ```

2.  Set up a virtual environment and install dependencies:
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    pip install -e .
    ```

3.  Configure system and service settings:
    Configuration files are located at `supabase_config.toml` and `zero_native.toml`. These must be customized to integrate the framework with necessary API endpoints, data stores, and hardware specifications.

## 🛠️ Core Concepts

`ai-oracle` operates by balancing model execution, performance measurement, and system configuration.

### Model & Project Standards

The system defines expectations and standards via core model files:
*   **`src/model_config.py`**: Manages global model parameters and configurations.
*   **`src/project_standards.py`**: Defines the structural rules and standards governing the project execution.
*   **`src/core/user_model.py`**: Handles the definition and structuring of user-input and output data.

### Orchestration & API

The framework facilitates flexible model usage through dedicated API layers:
*   **`src/api/mistral_api_client.py`**: Client interface for interacting with specific LLM services.
*   **`src/api/plugin_service.py`**: Service layer for managing external plug-in integrations.
*   **`src/core/prompt_graph_hooks.py`**: Defines the logic for graph-based prompting pipelines.

### Performance & Benchmarking

The core strength of the framework lies in its rigorous performance measurement abilities:
*   **`src/benchmarks/weight_streaming_benchmarks.py`**: Scripts dedicated to performance benchmarking using weight streaming algorithms.
*   **`src/benchmarks/nclt_benchmark.launch.py`**: Mechanism for launching and tracking standardized workload benchmarks.

### System & Diagnostics

Utility and diagnostic tools ensure system coherence and metric tracking:
*   **`src/core/fm_diagnostics.py`**: Modules for diagnosing the performance and configuration of the foundational model components.
*   **`src/network/monitor_service.py`**: Service for real-time monitoring of system and network activity.
*   **`src/utils/key_manager.py`**: Secure handling and management of API keys and system credentials.

## ⚙️ Usage

### Running Benchmarks

To execute high-throughput tests, use the benchmark launchers. The NCLT benchmark specifically provides methods for structured stress testing:
```bash
python src/benchmarks/nclt_benchmark.launch.py --preset=default
```

### Running Worker Implementation

Execute concrete workload execution and data processing through the primary worker implementation:
```bash
python src/worker_implementation.py --mode=evaluation --preset=<preset_name>
```

### Advanced Interaction (CLI)

The command-line interface provides focused interaction capabilities:
*   **LLM Specific Queries:** Access functionality targeted at specific data sets (e.g., Gemini/GPT related via `agt_adapter_cli.py`).
*   **Health Monitoring:** Retrieve comprehensive operational status using diagnostics focused on external data streams (e.g., `garmin_health_data_cli.py`).

## 💻 Repository Structure

The repository is organized into modules governing operational aspects, model logic, utilities, benchmarking, and testing.

*   **`src/core/`**: Fundamental data modeling, evaluator algorithms, and core LLM logic.
*   **`src/api/`**: Interfaces for interacting with external services and systems.
*   **`src/benchmarks/`**: Scripts and interfaces for performance stress testing.
*   **`src/utils/`**: Helper functions for data manipulation, key management, and rich text structuring.
*   **`src/cli/`**: Command-line entry points for user interaction and workflow control.
*   **`src/visualization/`**: Modules for rendering performance metrics (e.g., `moe_plotter.py`).
*   **`src/tests/`**: Comprehensive test suites ensuring system stability and functional correctness.
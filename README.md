# rule-execution-grid

This project integrates policy management, dynamic agent execution, and geometric analysis to govern complex system operational flows. `rule-execution-grid` provides a framework for sophisticated orchestration of distributed actions guided by defined policies and spatial constraints.

## Features

*   **Policy Management:** Centralized loading and management of operational rules (`policy_loader`, `typeddict_rules`) defining system behavior.
*   **Dynamic Agent Execution:** Infrastructure to remotely execute agents (`remote_executor`) and decompose larger processes into composable modules (`compose_module`).
*   **Geometric Analysis:** Utilizes geometric functions to define and analyze spatial relationships required for operational decisions (`geometry_utils`, `geometry_entities`).
*   **Network Interaction:** Integrated modules for essential network tasks, including scanning and proxy approval (`arp_scanner`, `approval_proxy`).
*   **System Monitoring:** Captures and records metrics across execution cycles for robust assessment (`metrics_recorder`).
*   **Remote Backend:** Handles interaction with external systems, utilizing an Object Storage System (OSS) backend for state management (`oss_backend`).
*   **Self-Assessment:** Includes mechanisms to evaluate agent performance and system compliance (`self_assessment_agent`, `result_validator`).

## Setup

### Prerequisites

This project requires Python and Docker to establish the runtime environment, defined by the provided `dockerfile`.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/brzdev2/rule-execution-grid.git
    cd rule-execution-grid
    ```

2.  **Build and Run the environment (using Docker):**
    The provided `Dockerfile` will set up the necessary environment for executing the grid logic and agent infrastructure.
    ```bash
    docker build -t rule-execution-grid .
    docker run --rm -v $(pwd)/data:/data rule-execution-grid
    ```

3.  **Configuration:**
    Operational parameters are managed via specific TOML configuration files located in the root directory:
    *   `zero_native.toml`
    *   `module_config.toml`
    *   `supabase_config.toml`

## Functionality Overview

The core of the system is the `src/core` module, which defines the execution and decision-making flow.

### Core Workflow Components

*   **Policy Loading (`src/core/policy_loader.py`):** Retrieves rules and guidelines necessary for dynamic decision-making.
*   **Remote Execution (`src/core/remote_executor.py`):** Manages the delegation and monitoring of tasks to agents across the grid.
*   **Composition Module (`src/core/compose_module.py`):** Sequences complex tasks by breaking them down into executable steps.
*   **Metric Recording (`src/core/metrics_recorder.py`):** Captures performance and status metrics for traceability.
*   **OSS Backend (`src/core/oss_backend.py`):** Stores state, results, and operational history managed by the execution grid.
*   **Result Validation (`src/core/result_validator.py`):** Checks the validity and compliance of outcomes reported by executed agents.

### Specialized Modules

*   **Geometric Analysis (`src/geometry/`):** Used to determine spatial relationships and constraints, essential for contextual rule application.
*   **Network Operations (`src/network/`):** Modules implement tools for interacting with the system environment, such as scanning (`arp_scanner.py`) and managing access (`approval_proxy.py`).

The system operates by loading policies, applying geometric constraints derived from the state, executing the defined modules via the remote executor, recording the results and metrics, and finally validating the conclusion.
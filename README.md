# Grafana Observability Dashboard Agent

This workspace contains an IDE-agnostic and agent-agnostic custom observability assistant designed to generate and publish production-grade Grafana dashboards. The system leverages customizable SRE guidelines, metric schemas, and JSON templates defined in standard Markdown.

---

## 1. Using directly inside VS Code / Coding Agents

Because the core instructions and Grafana JSON templates are maintained in standard Markdown ([observability-agent.md](file:///Users/abhishek/Downloads/experiments/grafana-custom-agent-dev/observability-agent.md)), any coding agent you run in your IDE (VS Code, Cursor, etc.) can directly ingest and follow these rules.

### GitHub Copilot (VS Code)
You can direct Copilot to generate dashboards matching your organizational standards:
*   **Via Chat**: Ask Copilot in VS Code to reference the file using `#file:observability-agent.md` or `@observability-agent.md`.
    *   *Example prompt*: `"Generate a CPU monitoring dashboard JSON for application 1app based on the guidelines in #file:observability-agent.md"`
*   **Workspace Rules**: Copy the guidelines into a `.github/copilot-instructions.md` file in the root of your project. Copilot will automatically follow these rules for all dashboard generation tasks in the workspace.

### Claude Code / Cursor / Aider
*   **Claude Code**: Run Claude Code from your terminal in this directory. Reference the file in your chat:
    *   *Example prompt*: `"Create a memory usage dashboard JSON for application 1app following the patterns in observability-agent.md"`
*   **Cursor**: Use the `@` symbol in the Cursor Composer or Chat pane and select `observability-agent.md`.
    *   *Example prompt*: `"Create a time series CPU panel matching the grid layout in @observability-agent.md"`

---

## 2. Running via Agnostic CLI Script (`run_agent.py`)

[run_agent.py](file:///Users/abhishek/Downloads/experiments/grafana-custom-agent-dev/run_agent.py) is a **pure-Python script with zero third-party dependencies**. It uses standard library `urllib` calls to interface directly with the Gemini, OpenAI, or Anthropic HTTP endpoints, and executes local tools to save or publish your dashboards.

### Setup

1.  **Configure Environment Variables**:
    Set the provider, model, and corresponding API key:

    ```bash
    # Set the provider: "gemini", "openai", or "anthropic" (Defaults to "gemini")
    export API_PROVIDER="gemini"
    
    # Provider-specific Keys and Models (examples)
    export GEMINI_API_KEY="AIzaSy..."          # For Gemini
    export MODEL_NAME="gemini-1.5-flash"       # Optional: defaults to gemini-1.5-flash
    
    # OR for OpenAI
    # export API_PROVIDER="openai"
    # export OPENAI_API_KEY="sk-proj-..."
    # export MODEL_NAME="gpt-4o-mini"
    
    # OR for Anthropic
    # export API_PROVIDER="anthropic"
    # export ANTHROPIC_API_KEY="sk-ant-..."
    # export MODEL_NAME="claude-3-5-sonnet-20241022"
    ```

2.  **Configure Grafana (Optional)**:
    Set the Grafana URL and API Token to enable the agent to automatically publish dashboards to your live Grafana instance:

    ```bash
    export GRAFANA_URL="http://localhost:3000"
    export GRAFANA_TOKEN="glsa_your_service_account_token"
    ```

### Execution

Run the script directly with python 3:

*   **Command Line Mode**:
    ```bash
    python3 run_agent.py "Create a CPU and memory monitoring dashboard for application 1app and publish it"
    ```

*   **Interactive Mode**:
    ```bash
    python3 run_agent.py
    ```
    ```text
    --- Observability Agent Runner (Provider: GEMINI) ---
    What dashboard would you like to create? (e.g. 'Create a CPU dashboard for app 1app'):
    > Create a memory usage dashboard for app 1app and publish it
    ```

### Output Behavior
1.  **Local File**: The script saves the generated dashboard JSON to your local workspace (e.g. `dashboard_app_metrics_dashboard.json`).
2.  **Grafana Deployment**: If `GRAFANA_URL` and `GRAFANA_TOKEN` are provided and the prompt asks to publish/deploy, the script calls Grafana's API and returns the URL to access your new dashboard.

---

## 3. Customizing the System Instructions

To update dashboard styling, default units, layout specifications, or PromQL patterns:
*   Edit [observability-agent.md](file:///Users/abhishek/Downloads/experiments/grafana-custom-agent-dev/observability-agent.md).
*   Any agent (IDE extension or CLI runner) will pick up the updated guidelines instantly.

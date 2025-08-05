# run_demo_loop

A simple REPL (Read-Eval-Print Loop) assistant powered by the `openai-agents` package.

## Features

- Interactive command-line assistant
- Answers questions and performs simple tasks
- Powered by OpenAI's agent framework

## Getting Started

### Prerequisites

- Python 3.12 or higher
- [uv](https://github.com/astral-sh/uv) for dependency management

### Installation

1. **Clone the repository:**
   ```sh
   git clone <your-repo-url>
   cd run_demo_loop
   ```

2. **Create and activate a virtual environment:**
   ```sh
   uv venv
   .venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies:**
   ```sh
   uv add openai-agents
   ```

4. **Set up environment variables:**
   - Copy `.env_exapmle` to `.env` and add your `OPENAI_API_KEY`.

### Usage

Start the REPL assistant with:
```sh
uv run main.py
```

You can now type questions or commands, and the assistant will respond.

## File Structure

- `main.py` - Main REPL loop and agent logic
- `pyproject.toml` - Project dependencies
- `.env_exapmle` - Example environment file
- `README.md` - Project documentation

## Notes

- Make sure your `OPENAI_API_KEY` is set in the environment for full functionality.
- The assistant will not export traces if the API key is missing.

## License

Specify your license here (e.g., MIT, Apache 2.0, etc.)

---

Feel free to expand this README with more details as your project grows!

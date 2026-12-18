# FRIDAY

FRIDAY is a Python desktop voice assistant with a PyQt interface. Use the microphone and speakers for voice conversations, and choose a model in Settings.

## Run locally

From the repository root, create a virtual environment, then use the project setup script to install Python dependencies and Playwright browsers.

```sh
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```sh
python setup.py
python main.py
```

Open **Settings** using the gear button. For Gemini, enter and save your Gemini API key there. For Ollama, start your Ollama server and enter the model name in Settings.

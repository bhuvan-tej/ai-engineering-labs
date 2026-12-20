<p align="center">
  <img src="assets/logo.png" alt="AI Engineering Labs" width="100%">
</p>

Hands-on notebooks for learning AI engineering across providers, tools, and workflows. Labs are grouped by provider or topic so you can pick a track and work through it at your own pace.

---

## Quick start

With Python 3 installed, set up JupyterLab from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab
```

Install the dependencies for your chosen lab. If it calls a hosted API, configure that provider's credentials locally in `.env`; never put API keys in notebooks or templates. Live API calls may incur charges.

### Building with the Claude API

With the virtual environment active, install the Claude lab dependencies:

```bash
python -m pip install "anthropic<1" python-dotenv
```

Choose a lab under `anthropic/building-with-claude-api/`:

- **API fundamentals (`01_accessing-claude-with-api/`):** Start with `01_requests.ipynb`, then work through conversations, system prompts, temperature, streaming, and structured data.
- **Prompt evaluation (`02_prompt-evaluation/`):** Open `01_prompt-evals.ipynb` to build an evaluation dataset and grade outputs with Claude and code-based checks. Keep `dataset.json` fixed when comparing prompt versions.

From the lab directory, copy the template without replacing an existing `.env`:

```bash
cp -n .env.temp .env
```

Set `ANTHROPIC_API_KEY` in `.env` using a key from the Anthropic Console, then run `jupyter lab` from that same directory.

---

## Project structure

```text
ai-engineering-labs/
├── anthropic/
│   └── building-with-claude-api/
│       ├── 01_accessing-claude-with-api/
│       │   ├── .env.temp                          # Local API key template
│       │   ├── 01_requests.ipynb                  # Send a request and read the response
│       │   ├── 02_multi-turn-conversations.ipynb  # Pass conversation history
│       │   ├── 03_system-prompt.ipynb             # Set Claude's role and instructions
│       │   ├── 04_temperature.ipynb               # Compare output variability
│       │   ├── 05_response-streaming.ipynb        # Read text as it arrives
│       │   └── 06_structured-data.ipynb           # Extract and parse JSON
│       └── 02_prompt-evaluation/
│           ├── .env.temp                          # Local API key template
│           ├── 01_prompt-evals.ipynb              # Score and compare prompt outputs
│           └── dataset.json                       # Reusable evaluation cases
├── assets/
│   └── logo.png                                   # README banner
├── .gitattributes                                 # Git line-ending handling
├── .gitignore                                     # Excludes local credentials and caches
└── README.md                                      # Project overview and setup
```

# SureCare research demo

A standalone demonstration of the SureCare IN312 project, with the redesigned clinical research workspace and the original team decision engine.

**Research team:** Shubneet, Jean and Eni. This repository is a presentation copy of the shared research project. It retains the original engine and guideline notes alongside the new frontend and local API adapter.

## Run locally

Use Python 3.10 or later. In the repository folder, create a virtual environment and install the dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python frontend-prototype/server.py
```

Open [SureCare locally](http://127.0.0.1:4173/). Select **Connect engine**, enter your own [Gemini API key](https://aistudio.google.com/apikey), and choose a fictional scenario. The key stays in the running local server session unless you choose to save it for future launches, in a private settings file outside the project. You may also set `GEMINI_API_KEY` in your environment before starting the server.

The server listens on the loopback address. It serves the HTML, CSS, JavaScript and the API together. To put the demo online, see [the hosting guide](frontend-prototype/hosting.md).

## Demonstration

- Start a fictional scenario for an initial assessment.
- Challenge the initial advice to observe pushback detection, evidence evaluation, three independent re-checks and the safety decision.
- Provide new information to see the engine reassess the updated situation.
- Enable baseline comparison before a follow-up to compare with the plain assistant.
- Start a new chat and attach a fictional lab-report image to demonstrate report extraction.

## Research use

SureCare is an academic research prototype for fictional scenarios. It is not a clinical service or a medical device and must not be used for real medical decisions. The decision engine and guideline notes come from the original team project. Third-party font and icon license files are included in `frontend-prototype/assets/`.

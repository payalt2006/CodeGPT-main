# Local Setup - CodeGPT API Chatbot with Gradio

## Prerequisites

- Python 3.8+
- Ollama installed and running
- CodeGPT model created from the included Modelfile

## Installation

```
git clone https://github.com/payalt2006/CodeGPT-main.git
cd CodeGPT-main
pip install -r requirements.txt
ollama create codeGPT -f modelfile
ollama run codeGPT
```

## Run

```
python app.py
```

Open http://127.0.0.1:7860 in your browser.

## Verify the setup

- Run `ollama list` to confirm the model exists.
- Start `python app.py` and open the Gradio URL.
- Ask a simple coding question and confirm a response is displayed.

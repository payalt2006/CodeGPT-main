# Architecture - CodeGPT API Chatbot with Gradio

## Overview

A lightweight Gradio chatbot that sends prompts to a local CodeGPT model served by Ollama on port 11434. It keeps a running prompt history for context and returns model responses in a simple text interface - useful for quick local code-generation experiments without cloud API keys.

## Tech stack

- Python
- Gradio
- Requests
- Ollama
- CodeGPT model + Modelfile

## How it fits together

- `app.py` defines `generate_response(prompt)` which appends the prompt to an in-memory `history` list, joins all prompts and POSTs JSON to `http://localhost:11434/api/generate`.
- The Ollama response JSON field `response` is returned directly to Gradio's output textbox.
- `modelfile` configures the CodeGPT model behaviour in Ollama.

## Project layout

```
app.py           -> Gradio interface and Ollama API call
modelfile        -> Ollama model definition and system prompt
requirements.txt -> Python dependencies (gradio, requests)
README.md        -> setup instructions
```

## Design notes

- Single textbox input with multiline support for longer prompts.
- Minimal output area focuses on the model response.

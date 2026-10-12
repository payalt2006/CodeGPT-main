# Troubleshooting - CodeGPT API Chatbot with Gradio

If something is not working, work through the table below first. When opening an issue, include the error message and the steps you followed.

| Problem | Things to check |
| --- | --- |
| `Connection refused` on localhost:11434 | Start Ollama (`ollama serve`) and verify the model exists with `ollama list`. |
| Gradio does not launch | Install dependencies with `pip install -r requirements.txt`. |
| Model returns an error JSON | Check that the `codeGPT` model was created from the Modelfile. |

## General checklist

1. Confirm every prerequisite in [SETUP.md](SETUP.md) is installed.
2. Re-read the configuration in `.env.example` and ensure required values are set.
3. Check the terminal or browser console for the first error message - later errors are often consequences.
4. Search existing issues before opening a new one.

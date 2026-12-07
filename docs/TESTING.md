# Testing Guide - CodeGPT API Chatbot with Gradio

## Manual verification

- Run `ollama list` to confirm the model exists.
- Start `python app.py` and open the Gradio URL.
- Ask a simple coding question and confirm a response is displayed.

## Before opening a pull request

1. Run the checks above on your machine.
2. Re-run any affected flow after your final change.
3. Mention what you tested in the pull request description.

## Future improvements

Automated tests are tracked on the roadmap. Contributions adding unit or end-to-end tests are welcome.

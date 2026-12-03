# Private Personal Assistant

This is my MLOps homework project. The assistant uses retrieval-augmented
generation (RAG) to answer questions about sample documents. Python finds
a relevant file, Ollama generates an answer from its text, and Streamlit
displays the answer and the filename in a chat.

## Data sources

The `data` folder contains fictional text examples representing local
folders, email, Google Drive, and Telegram.

## Run on Windows

1. Install Python and Ollama, then open Ollama.
2. Download this repository and open its folder in VS Code.
3. Open Terminal → New Terminal and run these commands one at a time:

   ```powershell
   py -m pip install streamlit
   ollama pull gemma3:1b
   py -m streamlit run app.py --server.address 127.0.0.1
   ```

4. Open http://127.0.0.1:8501 in your browser.

## Example question

Ask **When is our team meeting?** The sample answer is **Thursday at
16:30 in the library**, with `telegram.txt` shown as the retrieved file.

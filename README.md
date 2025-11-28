# Product Recommendation Agent

## README

### Project Overview

A lightweight Gradio-based Product Recommendation Agent that suggests products from a built-in dataset based on category, budget and minimum rating. It also uses the OpenAI chat API to produce a friendly explanation for the recommended products.

### Features

* Simple, local product dataset (pandas DataFrame).
* Recommendation logic with category, budget and rating filters and an intelligent fallback.
* Natural-language explanation of recommendations using OpenAI Chat completion (gpt-4o-mini in the sample).
* Gradio UI with interactive inputs and a results table.

### Tech stack

* Python
* pandas, numpy
* Gradio (UI)
* OpenAI Python client


## Setup & Installation

1. Create a Python virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate   # macOS / Linux
venv\Scripts\activate     # Windows
```

2. Install dependencies. Add the exact pinned versions to `requirements.txt` if needed.

```bash
pip install gradio openai pandas numpy scikit-learn
```

3. Provide your OpenAI API key (two options):

* Export it in your shell before running:

```bash
export OPENAI_API_KEY="sk-..."   # macOS / Linux
setx OPENAI_API_KEY "sk-..."     # Windows (then restart terminal)
```

* Or run the small interactive snippet included in the notebook/`app.py` that asks for it and sets `os.environ["OPENAI_API_KEY"]`.

4. Run the app:

```bash
python app.py
```

If you use `demo.launch(share=True)`, Gradio will provide a public sharing link.

---

## Usage

1. Open the Gradio UI in the browser (local URL printed by Gradio or the shared link).
2. Select a Category (or "Any").
3. Input a maximum budget in ₹ (optional).
4. Choose a minimum rating via the slider.
5. Optionally describe the user's need in the "User Need" box.
6. Click **Recommend** to see the top 3 recommendations and a natural-language explanation.


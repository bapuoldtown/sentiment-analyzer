# Sentiment Analyzer

English sentiment analysis powered by **HuggingFace BERT** and presented through
a **Gradio** web interface. Designed to run in **Google Colab** with a single click.

---

## What it does

* Classifies English text as **POSITIVE 😊** or **NEGATIVE 😞**.
* Returns a confidence score for each prediction.
* Uses [`distilbert-base-uncased-finetuned-sst-2-english`](https://huggingface.co/distilbert-base-uncased-finetuned-sst-2-english) — a DistilBERT model fine-tuned on the Stanford Sentiment Treebank (SST-2).
* Exposes an interactive **Gradio** UI with built-in example sentences.

---

## Quick Start (Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bapuoldtown/sentiment-analyzer/blob/main/sentiment_analyzer.ipynb)

1. Click the badge above (or open `sentiment_analyzer.ipynb` in Colab manually).
2. *(Optional)* Switch the runtime to **GPU**: *Runtime → Change runtime type → T4 GPU*.
3. Run all cells: *Runtime → Run all*.
4. Use the Gradio UI that appears, or share the public link Gradio prints.

---

## Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/bapuoldtown/sentiment-analyzer.git
cd sentiment-analyzer

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook sentiment_analyzer.ipynb
```

---

## Project Structure

```
sentiment-analyzer/
├── sentiment_analyzer.ipynb   # Main Colab / Jupyter notebook
├── requirements.txt           # Python dependencies
└── README.md
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `transformers` | HuggingFace model & tokenizer |
| `torch` | PyTorch backend for inference |
| `gradio` | Interactive web UI |

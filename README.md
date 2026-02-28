# 🤗 Advanced Transformers & Hugging Face Assignment

**Course:** Artificial Intelligence / Deep Learning | **Marks:** 25

---

## 📁 Repository Structure

```
advanced-transformers/
├── notebooks/
│   └── Advanced_Transformers_Assignment.ipynb   ← Run this
├── dataset/
│   └── movie_reviews.csv                        ← Dataset CSV
├── outputs/                                     ← Auto-generated
│   ├── partA_attention_weights.png
│   ├── partB_pipeline_scores.png
│   ├── partC_attention_viz.png
│   ├── partD_confusion_matrix.png
│   ├── partD_results.png
│   ├── training_logs.csv
│   └── results_summary.txt
├── report/
│   └── Analytical_Report.pdf                   ← Written report
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

### Google Colab (Recommended — Free GPU)
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Upload `Advanced_Transformers_Assignment.ipynb`
3. Upload `movie_reviews.csv` to the Colab file browser
4. Runtime → Change runtime type → **GPU**
5. Run All

### Local
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Advanced_Transformers_Assignment.ipynb
```

---

## 📋 Parts Covered

| Part | Topic | Key technique |
|------|-------|---------------|
| A | Self-Attention from Scratch | Manual QKV, softmax, scaled dot-product |
| B | Hugging Face Pipelines | sentiment, zero-shot, text-generation |
| C | Tokenisation & Model Inspection | WordPiece, attention heatmaps |
| D | Fine-Tuning + Hub Push | Trainer API, Accuracy/Precision/Recall/F1 |

---

## 🔑 All Known Bugs Pre-Fixed

| Bug | Fix Applied |
|-----|------------|
| `evaluation_strategy` deprecated | Changed to `eval_strategy` |
| `logging_dir` deprecated | Removed entirely |
| `warmup_steps` → use ratio | Changed to `warmup_ratio=0.1` |
| `accelerate` version too old | Pinned `accelerate>=1.1.0` |
| `display()` not imported | Added `from IPython.display import display` |
| Output dirs not created | `os.makedirs(..., exist_ok=True)` at startup |
| `plt.close()` missing | Added after every `plt.show()` |
| `device=-1` deprecated | Changed to `device='cpu'` string |
| `save_total_limit` missing | Added `save_total_limit=1` |
| Duplicate `import os` | Centralised in cell 2 |
| CSV path fragile | Robust multi-path fallback |

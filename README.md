# AI-Learning-Hub
A comprehensive Flask-based web application demonstrating Machine Learning, Deep Learning, and Generative AI models with interactive visualizations, preprocessing pipelines, and educational demonstrations.

## Features

- Clean home page with three categories: Machine Learning, Deep Learning, and Generative AI.
- Separate model pages for each algorithm.
- Default datasets plus upload support where applicable.
- Robust CSV validation, missing-value handling, categorical encoding, and train/test split behavior.
- Metric cards, dataset previews, plots, rule tables, generated text sections, NER tables, and optional audio output.
- Project-local Hugging Face cache at `models/hf_cache`.

## Algorithms Included

Machine Learning:

- Linear Regression
- Naive Bayes: text MultinomialNB and numeric GaussianNB
- K-Nearest Neighbors
- Manual 1R Classifier
- K-Means Clustering
- DBSCAN Clustering
- Apriori Association Rules

Deep Learning:

- ANN for structured classification
- RNN, LSTM, and GRU for numeric sequence trend classification
- CNN for synthetic shape image classification

Generative AI / Transformers:

- Voice-Based Question Answering
- Text Generation
- Named Entity Recognition

Additional legacy routes are still available for sentiment, zero-shot classification, and translation.

## Folder Structure

```text
sample_datasets/       Default CSV, text, audio, and synthetic image datasets
static/css/            Application styling
static/charts/         Generated plots
static/uploads/        Uploaded files and previews
static/outputs/        Generated audio files
templates/             Flask templates
utils/                 Preprocessing, model, visualization, and Transformer helpers
models/hf_cache/       Local Hugging Face cache
app.py                 Flask application
generate_samples.py    Dataset generator
run_checks.py          End-to-end smoke checks
requirements.txt       Python dependencies
```

## Setup

Create or activate the virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\activate
```

Install dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Generate or refresh datasets:

```powershell
python generate_samples.py
```

Run the Flask app:

```powershell
python app.py
```

Open:

```text
http://127.0.0.1:5000/
```

## Testing

Run:

```powershell
python run_checks.py
```

The script checks folder structure, dataset sizes, core model helpers, GET routes, and default POST workflows for the main demos.

## Demo Guide

1. Open the home page.
2. Choose Machine Learning, Deep Learning, or Generative AI.
3. Open a model.
4. Keep "Use sample" checked for a quick demo, or upload a compatible file.
5. Adjust model-specific parameters.
6. Run the model and explain the output metrics, plot, table, text, or audio.

## Notes

- PyTorch is used with `torch.set_num_threads(1)` for safer demo performance.
- Transformers use `models/hf_cache` inside the project folder.
- Transformer routes first try locally cached Hugging Face models in `models/hf_cache`. If a model is not available, the app uses question-aware/local fallback behavior instead of hanging or crashing.
- Voice QA accepts WAV input. For other formats, use the typed question fallback.
- CNN uses synthetic shape classes generated under `sample_datasets/cnn_image_dataset`.

## Common Fixes

- Missing sample files: run `python generate_samples.py`.
- CSV format errors: ensure the file has headers and required target columns.
- No Apriori rules: lower support, confidence, or lift thresholds.
- Invalid KNN K value: choose a K smaller than the training sample count.
- Transformer download issues: verify internet access or pre-cache models in `models/hf_cache`.

# sentiment-lab

[한국어](README.md) · **English**

- `sentiment-lab` is a sandbox for experimenting with and training the news sentiment model, kept separate from QAIMA's production code.
Experiment code, data preprocessing, training, evaluation, and single-sample inference tests run independently here, on the assumption that only the validated model and a minimal inference module are later moved to `qaima/analysis/`.

## Sources
- Kakao Bank's KF-DeBERTa model, shared on Hugging Face
- First fine-tuning on finance_sentiment_corpus, published on GitHub
- Second fine-tuning on real news data collected by QAIMA
- https://huggingface.co/kakaobank/kf-deberta-base
- https://github.com/ukairia777/finance_sentiment_corpus

## Principles

- An independent experiment space separate from `qaima/analysis/`
- Path management based on `pathlib.Path`
- Windows environment
- Currently contains only experiment code, with no integration into the production FastAPI

## Directory Structure

```text
sentiment-lab/
  README.md
  requirements.txt
  .gitignore
  config/
    __init__.py
    paths.py
    labels.py
  data/
    raw/
    interim/
    processed/
  models/
    .gitkeep
  outputs/
    eval/
    logs/
    predictions/
  scripts/
    __init__.py
    prepare_finance_corpus.py
    prepare_real_news.py
  src/
    __init__.py
    dataset.py
    preprocess.py
    train.py
    evaluate.py
    inference_test.py
    utils.py
```

## File Roles

- `config/paths.py`: Manages the project root, data, model, and output paths
- `config/labels.py`: Defines sentiment labels and their mapping
- `scripts/prepare_finance_corpus.py`: Skeleton script for cleaning the financial sentiment corpus
- `scripts/prepare_real_news.py`: Skeleton script for preprocessing real news samples
- `src/preprocess.py`: Functions that build the model input text
- `src/dataset.py`: Utilities that validate DataFrame columns
- `src/train.py`: Training entry point skeleton focused on loading the model and tokenizer
- `src/evaluate.py`: Function skeleton for extending evaluation
- `src/inference_test.py`: Runs a single-sample inference test
- `src/utils.py`: Seed fixing and JSON saving helpers

## Example Run Order

Example:
- `python -m venv .venv`
- `.venv\Scripts\activate`
- `pip install -r requirements.txt`
- `python -m src.inference_test`

Recommended flow:
- Place the raw data: `data/raw/`
- Write and run the preprocessing script: `python -m scripts.prepare_finance_corpus`
- Check the experimental training entry point: `python -m src.train`
- Check single-sample inference: `python -m src.inference_test`

## Colab Training Example

Upload the whole `sentiment_lab/` folder to Colab, move into it, and run:

```bash
cd /content/sentiment_lab
pip install -r requirements.txt
```

First fine-tuning:

```bash
python -m src.train \
  --stage first \
  --input data/processed/finance_sentiment_train.csv \
  --output-dir models/kf_deberta_sentiment_v1 \
  --model-name kakaobank/kf-deberta-base \
  --epochs 3 \
  --train-batch-size 8 \
  --eval-batch-size 8 \
  --learning-rate 2e-5
```

Second fine-tuning:

```bash
python -m src.train \
  --stage second \
  --input data/processed/real_news_sentiment_train.csv \
  --output-dir models/kf_deberta_sentiment_v2 \
  --model-name models/kf_deberta_sentiment_v1 \
  --epochs 2 \
  --train-batch-size 8 \
  --eval-batch-size 8 \
  --learning-rate 1e-5 \
  --oversample \
  --oversample-target 350
```

In the second stage, oversampling is applied only to the train split. The validation split keeps the real news distribution, so check `eval_macro_f1`, `eval_negative_f1`, and `eval_positive_f1` together.

Training outputs:

- `models/kf_deberta_sentiment_v1/`: First-stage model
- `models/kf_deberta_sentiment_v2/`: Second-stage model
- `eval_metrics.json`: Evaluation metrics
- `training_config.json`: Training settings and label distribution

## Notes

- Downloading the model and loading its weights can take time, depending on the network and the local cache.

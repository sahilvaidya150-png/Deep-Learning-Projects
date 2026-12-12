# 🧠 Deep Learning Projects

A collection repository for deep-learning and NLP experiments implemented with Python and TensorFlow/Keras.

## Current project: Movie Review Sentiment Analysis

The current notebook-based project explores binary sentiment classification: predicting whether a movie review expresses positive or negative sentiment.

### Intended workflow

1. Load the movie-review dataset.
2. Inspect labels and text quality.
3. Clean and tokenize review text.
4. Convert text into model-ready sequences or vectors.
5. Split data into training and evaluation sets.
6. Train the implemented neural network.
7. Evaluate predictions on held-out data.
8. Test the model on new review text.

### Technologies

- Python
- Pandas and NumPy
- TensorFlow / Keras
- scikit-learn
- Matplotlib
- Natural Language Processing

## Repository contents

The current repository includes a movie-review sentiment-analysis notebook. Update this section if additional notebooks or datasets are added.

## Run locally

```bash
git clone https://github.com/sahilvaidya150-png/Deep-Learning-Projects.git
cd Deep-Learning-Projects
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install the libraries used by the notebook (add a pinned `requirements.txt` after confirming the exact imports), then launch:

```bash
python -m pip install jupyter pandas numpy matplotlib scikit-learn tensorflow
jupyter notebook
```

## Results to document

Before presenting this as a completed model, record the actual implementation and measured results from the notebook:

- Dataset name, source, license, and number of records
- Train/validation/test split
- Tokenizer/vectorization method and vocabulary size
- Actual network architecture
- Accuracy, precision, recall, F1-score
- Confusion matrix and training curves
- Example predictions with appropriate caveats

Do not add estimated or illustrative metrics as if they were measured results.

## Future improvements

- Add a reproducible `requirements.txt`.
- Add dataset provenance and setup instructions.
- Export evaluation plots into an `images/` directory.
- Add a small prediction example or demo.
- Consider a baseline model before comparing neural networks.

## Author

**Sahil Vaidya** · [GitHub](https://github.com/sahilvaidya150-png)

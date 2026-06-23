# Hate Speech Detection System

A machine learning-based system for detecting hate speech, offensive language, or neutral content in text. This project includes a user-friendly web interface built with Streamlit.

## Features

- **Multiple ML Models**: Random Forest, Decision Tree, and AdaBoost classifiers
- **Interactive Web UI**: Easy-to-use Streamlit interface for real-time predictions
- **Detailed Analysis**: Shows prediction confidence and probability distribution
- **Text Preprocessing**: Automatic text cleaning and normalization

## Installation

1. Install required packages:
```bash
pip install -r requirements.txt
```

2. Download NLTK stopwords (will be done automatically, but you can also run):
```python
import nltk
nltk.download('stopwords')
```

## Usage

### Step 1: Train the Models

First, make sure you have the `labeled_data.csv` file in the project directory. Then run:

```bash
python train_and_save_models.py
```

This will:
- Load and preprocess the dataset
- Train three different models (Random Forest, Decision Tree, AdaBoost)
- Save the models and vectorizer to disk

### Step 2: Run the Web Interface

```bash
streamlit run app.py
python -m streamlit run app.py --server.port 8501
```

The application will open in your default web browser at `http://localhost:8501`

### Step 3: Use the Interface

1. Select a model from the sidebar (Random Forest, Decision Tree, or AdaBoost)
2. Enter or paste text in the text area
3. Click "Analyze Text" to get predictions
4. View the results including:
   - Main prediction (Hate Speech, Offensive Language, or Neither)
   - Confidence score
   - Detailed probability distribution for all classes

## Project Structure

```
.
├── app.py                          # Streamlit web application
├── preprocessing.py                # Text preprocessing functions
├── train_and_save_models.py       # Model training script
├── requirements.txt                # Python dependencies
├── labeled_data.csv                # Dataset (required)
├── rf.joblib                       # Random Forest model (generated)
├── decision.joblib                 # Decision Tree model (generated)
├── ada.joblib                      # AdaBoost model (generated)
└── count_vectorizer.joblib         # Text vectorizer (generated)
```

## Model Performance

Based on the training notebook:
- **Random Forest**: ~84.1% accuracy
- **Decision Tree**: ~82.2% accuracy
- **AdaBoost**: ~84.7% accuracy

## Text Preprocessing Pipeline

The system applies the following preprocessing steps:
1. Convert to lowercase
2. Remove punctuation
3. Remove newlines, tabs, and extra spaces
4. Remove quotes and possessive markers
5. Remove stopwords
6. Convert to feature vectors using Bag of Words (75 features)

## Class Labels

- **0 / Hate Speech**: Content that promotes hatred or violence
- **1 / Offensive Language**: Content that is offensive but not hate speech
- **2 / Neither**: Neutral content

## Notes

- The models are trained on a dataset of labeled tweets
- The preprocessing pipeline matches the training pipeline exactly
- Make sure to train the models before using the web interface
- The vectorizer must be saved during training for predictions to work

## Troubleshooting

**Issue**: "Model file not found"
- **Solution**: Run `train_and_save_models.py` first to generate the model files

**Issue**: "Vectorizer not found"
- **Solution**: The vectorizer is created during training. Make sure `train_and_save_models.py` completed successfully

**Issue**: NLTK stopwords error
- **Solution**: The script will automatically download stopwords, but you can manually run:
  ```python
  import nltk
  nltk.download('stopwords')
  ```

## License

This project is for educational purposes.


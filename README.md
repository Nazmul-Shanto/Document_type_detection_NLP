# Document Type Detection Using NLP

A Natural Language Processing (NLP) project that explores machine learning approaches for multiclass document type classification using two datasets.

## Project Overview

The objective of this project is to classify documents into their respective categories based on textual content. Different text preprocessing techniques, feature extraction methods, and machine learning algorithms are implemented and evaluated to compare their classification performance.

## Datasets

This project uses two datasets:

| Dataset | File Name |
|---|---|
| Dataset 1 | `dataset_1_unified_multiclass.csv` |
| Dataset 2 | `dataset_2_dosspre_multiclass.csv` |

Both datasets contain:
- `text`: Document text
- `label`: Corresponding document category

**Note:** The datasets are not included in this repository. Download them separately and upload them when prompted by Google Colab.

## Methodology

### 1. Text Preprocessing

The following preprocessing techniques are applied:

- Case Folding
- Tokenization
- Synonym Substitution
- Punctuation Removal
- Stopword Removal
- Stemming
- Lemmatization

### 2. Feature Extraction

Two text representation techniques are explored:

- **Bag of Words (BoW):** Represents documents based on word frequencies.
- **TF-IDF:** Represents documents based on term frequency and inverse document frequency.

### 3. Machine Learning Algorithms

Three classification algorithms are implemented:

- **Multinomial Naive Bayes**
- **Logistic Regression**
- **Linear Support Vector Machine (LinearSVC)**

Each algorithm is evaluated using both BoW and TF-IDF representations.

### 4. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

A final comparison table presents the performance of all six model configurations across both datasets.

## Technologies & Libraries

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- spaCy

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Run the notebook cells sequentially.
4. When prompted, upload both CSV datasets:
   - `dataset_1_unified_multiclass.csv`
   - `dataset_2_dosspre_multiclass.csv`
5. Allow the notebook to download the required NLTK resources.
6. Execute the remaining cells to train and evaluate the models.
7. Review the final model comparison table.

## Repository Structure

```text
Document-Type-Detection-NLP/
│
├── Document_type_detection_NLP.ipynb
├── README.md
└── .gitignore
```

## Project Type

Academic Project – Natural Language Processing (NLP)

**Course:** Natural Language Processing (Midterm Project)

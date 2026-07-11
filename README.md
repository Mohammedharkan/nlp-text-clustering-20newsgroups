# Natural Language Processing with Text Clustering

This project demonstrates the use of Natural Language Processing (NLP) techniques to analyze and cluster text documents from the 20 Newsgroups dataset. The project focuses on text preprocessing, feature extraction, unsupervised learning, model evaluation, and visualization using Python and Scikit-learn.

---

## Project Overview

The goal of this project is to group similar text documents without using predefined labels. Different NLP techniques are applied to convert text into numerical features before clustering the documents using unsupervised learning algorithms.

The project also evaluates the clustering quality and demonstrates how new unseen documents can be assigned to existing clusters.

---

## Dataset

Dataset 20 Newsgroups

The dataset contains approximately 20,000 documents collected from twenty different discussion groups covering various topics such as computers, science, sports, politics, religion, and more.

Dataset Source

httpsscikit-learn.orgstabledatasetsreal_world.html#newsgroups-dataset

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Gensim
- Matplotlib

---

## Project Workflow

### 1. Data Loading

- Load the 20 Newsgroups dataset
- Explore categories
- Create a DataFrame
- Inspect the dataset

---

### 2. Text Preprocessing

- Convert text to lowercase
- Remove punctuation
- Remove stopwords
- Tokenize text
- Remove empty documents

---

### 3. Text Representation

The project compares different text representation techniques including

- Bag of Words (BoW)
- TF-IDF
- Pre-trained Word Embeddings (GloVe)

---

### 4. Unsupervised Learning

Two clustering algorithms are applied

- K-Means Clustering
- Hierarchical Clustering

---

### 5. Cluster Analysis

The project identifies the most important words inside each cluster to better understand the generated document groups.

---

### 6. Model Evaluation

The clustering model is evaluated using

- Silhouette Score

The project also demonstrates clustering predictions for new unseen documents.

---

### 7. Visualization

Principal Component Analysis (PCA) is used to reduce the feature space and visualize the generated clusters in two dimensions.

---

## Project Structure

```
nlp-text-clustering-20newsgroups

│
├── notebooks
│      NLP_Text_Clustering.ipynb
│
├── reports
│      NLP_Text_Clustering_Report.pdf
│
├── images
│
├── README.md
│
└── requirements.txt
```

---

## Results

The project successfully demonstrates a complete Natural Language Processing workflow including

- Text preprocessing
- Feature extraction
- Word embeddings
- K-Means clustering
- Hierarchical clustering
- Cluster interpretation
- Prediction of new documents
- PCA visualization
- Silhouette Score evaluation

---

## How to Run

1. Clone the repository.

```bash
git clone httpsgithub.comyour-usernamenlp-text-clustering-20newsgroups.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

4. Run all cells.

---

## References

- httpsscikit-learn.org
- httpswww.nltk.org
- httpsradimrehurek.comgensim
- httpsnumpy.org
- httpspandas.pydata.org

---

## Author

Mohammed Harkan

Business Intelligence Analyst Student

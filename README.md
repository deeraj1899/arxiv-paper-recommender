# ArXiv Scientific Paper Recommender System

This repository contains a robust Content-Based Recommender System for scientific papers, utilizing the ArXiv dataset. The project is designed to help researchers find relevant papers efficiently by analyzing text features (titles and summaries) and metadata (categories and authors).

## Features

- **Custom TF-ICF Algorithm**: Implements Term Frequency - Inverse Category Frequency (TF-ICF) to better distinguish unique terms across different scientific domains, improving upon standard TF-IDF.
- **Multimodal Feature Representation**: Combines text features (TF-ICF), categorical features (one-hot encoded), and author presence matrices to compute similarity.
- **Cosine Similarity Engine**: Efficiently ranks and recommends the most similar papers based on mathematical distance between document vectors.
- **Rich Interactive UI**: Uses the `rich` Python library to display beautifully formatted and styled recommendation tables directly in the terminal or notebook.
- **Support for Targeted Queries**: Allows searching for papers not just by index, but also via custom text queries, while optionally filtering by authors or scientific categories.

## Project Structure

- `Notebook_009.ipynb`: The core Jupyter Notebook containing data preprocessing, feature engineering, recommender engine construction, and interactive testing cells.
- `Report_009.pdf`: Comprehensive project report, containing mathematical foundations, evaluations, and insights.
- `arXiv_scientific dataset.csv`: The dataset used for training the recommender system (ignored in Git if too large).
- `plots/`: Directory containing visualizations generated during exploratory data analysis (EDA).

## Prerequisites and Installation

To run the notebook locally, you need Python installed. Install the required dependencies using pip:

```bash
pip install pandas numpy scikit-learn rich matplotlib seaborn
```

## Usage

Open the `Notebook_009.ipynb` in Jupyter Notebook or Jupyter Lab:

```bash
jupyter notebook Notebook_009.ipynb
```

The notebook guides you through:
1. Loading and cleaning the dataset.
2. Computing the custom TF-ICF matrix for 15,000 top features.
3. Incorporating 138 scientific categories and the top 2000 most frequent authors.
4. Using functions like `recommend_similar_papers()` and `recommend_papers_for_query()` to get tailored results.

## Algorithms Explained

- **TF-ICF**: Instead of penalizing terms that appear in many documents (IDF), ICF penalizes terms that appear in many *categories*. This ensures domain-specific keywords are given higher importance.
- **Sparse Matrices**: Highly optimized execution utilizing `scipy.sparse.csr_matrix` and `hstack` ensures that operations across the ~136,000 papers remain extremely fast and memory-efficient.

## Author

[Deeraj1899](https://github.com/deeraj1899)

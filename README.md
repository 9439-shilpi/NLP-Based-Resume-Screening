# Recruitment NLP Project

## Project Overview
This project develops an NLP-based recruitment screening and ranking system. It compares job descriptions (JDs) with candidate CVs and produces a ranked shortlist.

## Dataset
- 300 synthetic CVs
- 6 job categories
- 6 job descriptions
- Synthetic recruiter feedback for sentiment analysis
- Shortlist labels are based on job-family matching and are proxy labels, not actual recruiter decisions.

## Project Components
- C1: Data Preparation and Preprocessing
- C2: Text Representation using TF-IDF and Word2Vec
- C3: Skill Matching
- C4: Document Ranking
- C5: Linear SVM
- C6: Neural Network with Backpropagation
- C7: Sentiment Analysis
- C8: Integration and Reproducibility

## Installation

Create and activate the Python environment, then install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Demo

1. Open `demo.ipynb` in Jupyter Notebook or VS Code.
2. Run the notebook cells in order.
3. Enter a job description in the demonstration cell.
4. The system ranks the 300 candidate CVs.
5. The top 10 candidates are displayed with:
   - Semantic similarity
   - Skill-match score
   - Classifier probability
   - Final ranking score

The ranked shortlist is saved to `results/ranked_shortlist.csv`.

## Model and Reproducibility
- Random seed: 42
- Word2Vec embeddings are trained on the training data.
- The trained neural network, scaler and Word2Vec model are saved in the `models/` folder.
- The demo uses these saved model files.

## Limitations
The CVs and recruiter feedback are synthetic. Shortlist labels are proxy labels based on job-family matching. Therefore, results should not be interpreted as real-world recruitment decisions.

## Technologies
Python, Pandas, NumPy, Scikit-learn, Gensim, PyTorch, NLTK and Jupyter Notebook.


Submitted by: Sunandana Sahoo
University: SRH University of Applied Sciences Hamburg
Programme: M.Sc. Applied Data Science & Artificial Intelligence
Project: Natural Language Processing (NLP)
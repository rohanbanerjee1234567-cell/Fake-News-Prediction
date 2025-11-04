# 📰 Fake News Prediction

**This project classifies news articles as _Fake_ or _Real_** using natural language processing and a Logistic Regression model.

---

## Project summary
- **Task:** Binary classification — Fake vs Real news  
- **Model used:** Logistic Regression (from scikit-learn)  
- **Text processing:** TF-IDF vectorization, stopword removal, Porter stemmer (NLTK)  
- **Training file used in notebook:** `data/train.csv`  
- **Saved model file:** `models/Logistic_Regression_model.pkl`  

---

## Repository structure
```
Fake-News-Prediction/
├── data/
│   └── train.csv
├── notebooks/
│   └── FakeNewsPrediction_rbmlprjct.ipynb
├── models/
│   └── Logistic_Regression_model.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Setup / How to run locally
```bash
git clone https://github.com/yourusername/Fake-News-Prediction.git
cd Fake-News-Prediction
python -m venv venv
venv\Scripts\activate  # or source venv/bin/activate
pip install -r requirements.txt
```
Then run the notebook:
```bash
jupyter notebook notebooks/FakeNewsPrediction_rbmlprjct.ipynb
```

---

## Results / Performance
Fill in after running:
- **Training accuracy: 0.9863581730769231**  
- **Testing accuracy: 0.9790865384615385**  

---

## Notes/ Future Improvemens that can be made
- Try alternative models or vectorizers.
- Use GridSearchCV for tuning.
- Bundle vectorizer + model with a pipeline.

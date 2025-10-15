# 🎬 IMDB Reviews Sentiment Prediction

This project predicts whether a movie review from the **IMDB dataset** expresses a **positive** or **negative** sentiment using Machine Learning / Deep Learning techniques.

---

## 🧠 Project Overview

Sentiment analysis is one of the most common applications of Natural Language Processing (NLP).  
In this project, we built a model that classifies IMDB movie reviews as **Positive** or **Negative** based on their textual content.

---

## 📊 Dataset

- **Dataset:** [IMDB Movie Reviews Dataset](https://ai.stanford.edu/~amaas/data/sentiment/)
- **Samples:** 50,000 reviews (25,000 for training + 25,000 for testing)
- **Classes:**  
  - 1️⃣ Positive  
  - 0️⃣ Negative  

---

## ⚙️ Technologies Used

| Category | Tools / Libraries |
|-----------|-------------------|
| Language | Python |
| Data Handling | NumPy, Pandas |
| Text Processing | NLTK, re, TensorFlow/Keras Tokenizer |
| Model Building | TensorFlow / Keras (LSTM / RNN / Dense layers) |
| Visualization | Matplotlib, Seaborn |
| Environment | Google Colab |

---

## 🧩 Model Architecture

- **Embedding Layer** – Converts text into dense vector representations  
- **LSTM / GRU Layer** – Captures sequential context in the text  
- **Dense Layers** – For classification  
- **Output Layer** – Sigmoid activation to classify review as positive (1) or negative (0)


---

## Example Summary:
| Review                                            | Prediction  |
| ------------------------------------------------- | ----------- |
| "An excellent movie with brilliant performances." | 👍 Positive |
| "Waste of time, poorly written plot."             | 👎 Negative |


## 🚀 How to Run

1. **Clone the Repository**
   git clone https://github.com/your-username/IMDB-Reviews-Sentiment-Prediction.git
   cd IMDB-Reviews-Sentiment-Prediction


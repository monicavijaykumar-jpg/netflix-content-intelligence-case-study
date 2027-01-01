# Netflix Content Intelligence: Machine Learning Case Study
 
A machine learning case study developed as part of our college coursework by a team of three. The project explores the Netflix content catalog using data preprocessing, a content similarity (recommendation) engine and supervised classification models implemented in Python.
 
🔗 **Live Presentation & Case Study Deck:** [View Netlify Presentation](https://mlcasestudy-net-flix.netlify.app)
 
---
 
## 🚀 Project Overview
With the massive growth of streaming platforms, understanding content and predicting metadata patterns is essential. This academic case study uses the [Netflix Movies and TV Shows dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle (8,807 records, 12 features) to build an end-to-end machine learning workflow: data preprocessing, finding similar titles, training classification models, and comparing them to select the best one.
 
---
 
## 🛠️ Tech Stack & Libraries
- **Language:** Python (Google Colab and Jupyter Notebook)
- **Data Manipulation & Analysis:** Pandas, NumPy
- **Machine Learning & Preprocessing:** Scikit-Learn
- **Visualization:** Seaborn, Matplotlib
- **Hosting & Deployment:** Netlify (for presentation deck)
 
---
 
## 🔮 Predictions
Three attributes of a title are predicted from its metadata:
1. **Country:** whether the content was produced in the United States or in another country
2. **Age Rating:** the maturity rating category (e.g., TV-MA, TV-14, PG-13)
3. **Genre:** the primary genre of the title
 
---
 
## 🧭 Workflow
```mermaid
flowchart TD
    A([START]) --> B["1. Dataset Collection<br/>Kaggle Netflix Titles, 8,807 records, 12 features"]
    B --> C["2. Data Preprocessing<br/>Missing values, Label Encoding, TF-IDF"]
    C --> D["3. Content Similarity<br/>Cosine Similarity, Top-5 recommendations"]
    D --> E["4. Data Splitting<br/>80 percent training, 20 percent testing"]
    E --> F["5. Apply Classification Algorithms<br/>Gradient Boosting, AdaBoost, SGD, Ridge"]
    F --> G["6. Model Evaluation Metrics<br/>Accuracy, Precision, Recall, ROC Curve, ROC-AUC"]
    G --> H["7. Compare Classification Models"]
    H --> I["8. Select Best Performing Model"]
    I --> J([END])
```
 
---
 
## 🧹 1. Data Preprocessing
- **Handling Missing Values:** The dataset contains 4,307 missing values. Missing text entries in director, cast and country were replaced with `Unknown`, and missing ratings were replaced with `Not Rated`. The 13 rows with a missing date added or duration could not be replaced, so they were deleted (8,794 records remain).
- **Label Encoding:** Converted categorical text classes into numerical integer labels.
- **TF-IDF Vectorization:** Transformed textual descriptions into numerical feature vectors for the similarity engine and the classification models.
 
---
 
## 🎬 2. Content Similarity (Recommendation Engine)
- TF-IDF vectors of the title descriptions are compared using **Cosine Similarity**.
- Searching for a movie or TV show returns the **top 5 most similar titles**.
 
---
 
## 🤖 3. Supervised Models & Machine Learning
The data is split into **80% training** and **20% testing**, and each model is trained separately for the three prediction tasks. The training time of every model is also recorded.
 
| Model | Type |
|---|---|
| **Gradient Boosting** | Boosting ensemble that builds small decision trees one after another, each correcting the previous ones |
| **AdaBoost** | Boosting ensemble of weak learners that gives more weight to wrongly predicted titles |
| **SGD Classifier** | Linear classifier trained with Stochastic Gradient Descent |
| **Ridge Classifier** | Linear classifier with L2 (Ridge) regularization |
 
**Evaluation metrics:** Accuracy, Precision, Recall, ROC Curve and ROC-AUC Score.
 
---
 
## 📈 4. Results & Conclusion
 
**Test accuracy (%)**
 
| Prediction Task | Gradient Boosting | AdaBoost | SGD Classifier | Ridge Classifier |
|---|---|---|---|---|
| Country | 74.59 | 67.25 | 79.53 | **81.47** |
| Age Rating | 46.03 | 37.97 | **48.70** | 46.50 |
| Genre | 56.33 | 36.18 | **61.07** | 60.45 |
 
**Best model per task (by Macro F1):** Country: Ridge Classifier (0.8114), Age Rating: SGD Classifier (0.4642), Genre: SGD Classifier (0.6300).
 
**Key findings**
- The linear models (**SGD Classifier** and **Ridge Classifier**) performed better than the boosting models on all three tasks.
- **SGD Classifier** gave the highest overall predictive edge (best on Age Rating and Genre, close second on Country), so it is selected as the best performing model.
- **AdaBoost** scored the lowest on every task, and **Gradient Boosting** was the slowest to train (about 70 to 75 seconds for Age Rating and Genre, compared with about 1 to 2.5 seconds for the linear models).
 
---
 
## ✨ Acknowledgments
This project was successfully designed and implemented as a collaborative college assignment by our team of three. Special thanks to our staff who encouraged us to do this study.
 

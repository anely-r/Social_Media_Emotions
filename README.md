# Social Media and Emotions Analysis

## 🎯 Project Overview

This data science project investigates the complex relationship between daily social media usage time, dominant emotional states, and key demographic variables (Age, Gender, Platform). The primary goal is to determine whether social media usage time is significantly influenced by the emotion a user reports and to identify unique usage patterns across demographic groups.

## 📊 Key Findings

* **Statistical Significance (ANOVA):** The analysis confirmed that the differences in daily usage time among users reporting different dominant emotions (**Happiness, Anxiety, Boredom, etc.**) are **statistically highly significant** ($P \ll 0.05$).
* **High Usage = High Emotion:** Users reporting **Happiness** and **Anxiety** have the highest median daily usage times, suggesting that high-energy emotional states drive longer engagement.
* **Anxiety Outliers:** The data revealed a critical finding: a small but distinct subpopulation of users reporting **Anxiety** engages in **exceptionally long periods of use**, indicating a potential area of concern for user well-being.
* **Gender Differences:** Female users show a higher reported count for **Happiness**, while male users spend more time on the platform when reporting **Boredom**.

## 🛠️ Repository Contents

* `Social_Media_Emotions.ipynb`: The main Jupyter Notebook containing data cleaning, descriptive statistics, visualization, ANOVA analysis, and the machine learning prediction model.
* `data/social_media_emotions.csv`: The dataset used for the analysis.
* `requirements.txt`: List of required Python packages (`pandas`, `seaborn`, `statsmodels`, `sklearn`, etc.).

## 📑 Data Sources

The dataset for this analysis was sourced from Kaggle, ensuring the project is built upon publicly available and traceable data:

* **Primary Dataset:** **Social Media Usage and Emotional Well-being**
    * **Source:** Kaggle Datasets
    * **URL:** [https://www.kaggle.com/datasets/emirhanai/social-media-usage-and-emotional-well-being](https://www.kaggle.com/datasets/emirhanai/social-media-usage-and-emotional-well-being)
    * **Description:** Contains user metrics including Age, Gender, Platform, Daily Usage Time, and Dominant Emotion, which serves as the foundation for the predictive and statistical models.

## 💻 How to Run the Project

1.  **Clone the Repository:** `git clone [YOUR REPO LINK]`
2.  **Navigate to the Root Directory:** `cd [PROJECT FOLDER NAME]`
3.  **Install Dependencies:** `pip install -r requirements.txt`
4.  **Open the Notebook:** Run `jupyter notebook` and open the `Social_Media_Emotions.ipynb` file.

**Note on File Path:** Since the Notebook is located in the `notebooks/` folder and the data is in `data/`, the data loading cell uses the correct relative path: `pd.read_csv('../data/social_media_emotions.csv')`.

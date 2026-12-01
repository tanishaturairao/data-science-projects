Data Science & AI Projects

Five beginner-to-intermediate data science projects completed during the InternCircle Data Science & AI internship, using Python, pandas, matplotlib, seaborn, scikit-learn and Streamlit.

Author: your name · LinkedIn: your LinkedIn link

Projects
#	Project	What I did	Key result	Open
1	Exploratory Data Analysis on Titanic	Cleaned the Titanic dataset (missing ages, deck, duplicates) and compared survival by sex, class and age	Women survived at about 74% vs about 19% for men; survival fell from 63% in 1st class to 24% in 3rd	Colab
2	Data Visualization	Built a histogram, box plot, bar chart, scatter plot and correlation heatmap on the tips dataset, combined into a 2x2 dashboard	Bill and tip are strongly related (r = 0.68); 70% of bills fall between $10 and $25	Colab
3	Sales Trend and Customer Churn Analysis	Analysed a generated e-commerce order table: monthly trend, categories, Pareto test, 90-day churn, business brief	Top 10% of customers bring 36% of revenue; December earns 3.1x February	Colab
4	First ML Classifier	Trained a decision tree to predict Titanic survival, with a baseline, confusion matrix and an overfitting study	79.7% test accuracy vs 59.4% baseline	Colab
5	Streamlit ML Web App	Deployed the Project 4 model as an interactive web app	Live app	Repo
Skills shown
Data cleaning and EDA: missing values, duplicates, groupby, pivot tables, date features
Visualization: matplotlib, seaborn, colour-blind-friendly palettes, honest axes
Machine learning: train/test split, baselines, decision trees, accuracy, confusion matrix, MSE, overfitting, cross-validation
Deployment: joblib model saving, Streamlit app, GitHub and Streamlit Community Cloud
Communication: a one-page business brief and written takeaways for every analysis
Notes on the data
Projects 1, 2 and 4 use public datasets loaded with seaborn (Titanic, tips).
Project 3 uses a generated (simulated) dataset, so its numbers show the method and not a real business.
Every result is an association in a small dataset, not proof of cause, and the notebooks state their limitations.
How to run a notebook
Click Colab in the table above (or upload the .ipynb file at colab.research.google.com).
Choose Runtime → Run all.

To run locally: pip install pandas numpy matplotlib seaborn scikit-learn jupyter, then open the notebook in Jupyter.

Folder structure
├── project-1-titanic-eda/
├── project-2-data-visualization/
├── project-3-sales-churn-analysis/
└── project-4-ml-classifier/

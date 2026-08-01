Douglas Perfume Product Analysis & Recommendation
Project Overview

This project was completed as part of my Data Analysis Bootcamp. The objective was to help Douglas identify the ideal characteristics for launching its own perfume line by analysing existing perfume products, customer reviews, and market trends.

The project combines data analysis, natural language processing, forecasting, and machine learning to generate data-driven product recommendations.

Project Objectives were to: analyse the perfume market using scraped product data; understand customer opinions through sentiment analysis; identify the product features associated with highly rated perfumes; forecast future trends; and recommend an optimal product configuration using machine learning. Project Components included: Data Collection (web scraped perfume product information from online stores. Collected: product information, prices, ratings, product attributes, and customer reviews). Sentiment Analysis
(processed over 62,000 customer reviews, used a BERT-based sentiment analysis model to classify reviews as: Positive, Neutral and Negative). Compared review sentiment with product ratings to understand customer satisfaction. Keyword Analysis (extracted the most frequently mentioned keywords from customer reviews, identified common product characteristics customers liked and disliked, used keyword frequency to highlight important product features and customer preferences). Forecasting (built a forecasting model to identify future trends within the perfume market, and used historical data to estimate future demand and support product planning).
Machine Learning Model (developed a Random Forest model to evaluate product characteristics and predict product quality, 
Model recommendations considered features such as:Scent profile, Product type, Price, Sustainability attributes, Product formulation, Customer Sentiment, Review Scores).

The model was used to identify combinations of product attributes most likely to result in a successful new perfume.

Repository Structure: presentation/, machine learning model/, forecasting/, keyword analysis/, sentiment analysis/ README.md

Technologies Used:
Jupyter Notebook - Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Pycaret (ML Model),
Google BERT,
Looker Studio,
Octoparse,
DBT.

The analysis identified the product characteristics most strongly associated with highly rated perfumes and combined these insights with customer sentiment and machine learning predictions to recommend an evidence-based concept for a new Douglas fragrance. The project demonstrates how multiple data analysis techniques can be integrated to support strategic product development.

Future Improvements:
Improve and automate the web scraper, 
Include additional product categories,
Expand data collection to more online retailers,
Incorporate sales data to improve prediction accuracy,

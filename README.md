# **QuantSentinel: Stock Market Prediction with News Sentiment Analysis**

\!(https://www.google.com/search?q=https://placehold.co/1200x600/1e293b/ffffff%3Ftext%3DQuantSentinel)

## **Overview**

**QuantSentinel** is a sophisticated financial analysis project that forecasts stock market movements by integrating quantitative historical price data with qualitative news sentiment analysis. Traditional stock prediction models often rely solely on historical price and volume data. This project enhances predictive accuracy by incorporating the sentiment of financial news headlines, providing a more holistic view of market dynamics.

The core idea is that market sentiment, as reflected in the news, is a significant driver of stock price fluctuations. By capturing and quantifying this sentiment, we can uncover patterns that are invisible to purely technical analysis.

This repository contains the complete workflow, from data collection and cleaning to feature engineering, model training, and prediction, demonstrating the power of combining Natural Language Processing (NLP) with time-series forecasting.

## **Key Features**

* **Hybrid Modeling Approach**: Combines historical stock prices (Open, High, Low, Close) with sentiment scores derived from news headlines.  
* **Sentiment Analysis**: Utilizes NLP to process and score the sentiment of daily financial news headlines, classifying them as positive, negative, or neutral.  
* **Time-Series Forecasting**: Employs a Random Forest Classifier to predict whether the stock index will close up (1) or down (0) on the following day.  
* **Data Integration**: Merges two distinct datasets—a historical stock price dataset (S\&P 500\) and a news headlines dataset.  
* **Feature Engineering**: Creates robust features by combining numerical stock data with categorical sentiment labels.

## **Methodology**

The project is executed in a series of well-defined steps to ensure clarity and reproducibility.

### **1\. Data Collection and Preparation**

* **Stock Data**: The project uses historical data for the S\&P 500 index.  
* **News Data**: A dataset of daily news headlines spanning several years is used.  
* **Data Cleaning**: Both datasets are meticulously cleaned. This includes handling missing values, standardizing date formats for merging, and preparing the text data for NLP analysis.

### **2\. Feature Engineering and Sentiment Analysis**

* **Text Preprocessing**: The news headlines are processed to remove non-alphabetic characters and convert the text to lowercase. All headlines for a given day are concatenated into a single text block.  
* **Sentiment Scoring**: A sentiment intensity analyzer (from a library like VADER or a similar tool) is used to calculate sentiment scores for the combined daily headlines.  
* **Label Creation**: Based on the sentiment scores, categorical labels ('positive', 'negative', 'neutral') are assigned to each day.  
* **Data Merging**: The sentiment labels are merged with the corresponding dates in the stock price dataset to create a unified feature set.

### **3\. Model Training and Prediction**

* **Feature Selection**: The Open, High, Low, and Close prices, along with the news sentiment, are used as features to predict the target variable. The target is a binary indicator representing whether the closing price increased (1) or decreased (0) compared to the opening price.  
* **Data Splitting**: The combined dataset is split into a training set and a testing set to evaluate the model's performance on unseen data.  
* **Model Implementation**: A **Random Forest Classifier** is chosen for this classification task. Its ensemble nature makes it robust and effective at handling a mix of numerical and categorical features.  
* **Training**: The model is trained on the training dataset to learn the relationship between the input features and the daily market direction.

### **4\. Evaluation**

* **Prediction**: The trained model is used to make predictions on the test set.  
* **Performance Metrics**: The model's accuracy is evaluated using a **confusion matrix** and a **classification report**. These metrics provide insights into its precision, recall, and overall ability to correctly predict market movements. The accuracy score is also calculated to give a single, clear measure of performance.

## **Technologies Used**

* **Python 3.x**  
* **Jupyter Notebook**  
* **Core Libraries**:  
  * pandas: For data manipulation, merging, and cleaning.  
  * numpy: For numerical operations.  
  * scikit-learn: For implementing the Random Forest model and evaluating its performance.  
  * re (Regular Expressions): For text preprocessing and cleaning of news headlines.  
  * *NLP Library (e.g., NLTK with VADER)*: For performing sentiment analysis.

## **How to Run This Project**

To replicate this analysis, follow the steps below:

1. **Clone the Repository**:  
   git clone \[https://github.com/your-username/QuantSentinel.git\](https://github.com/your-username/QuantSentinel.git)  
   cd QuantSentinel

2. **Set Up a Virtual Environment** (Recommended):  
   python \-m venv venv  
   source venv/bin/activate  \# On Windows: venv\\Scripts\\activate

3. **Install Dependencies**:  
   pip install pandas numpy scikit-learn notebook  
   \# Install any required NLP libraries, e.g.:  
   \# pip install nltk

4. **Download NLTK Data** (If using VADER):  
   import nltk  
   nltk.download('vader\_lexicon')

5. **Launch Jupyter Notebook**:  
   jupyter notebook

6. Open and run the stock-sentiment.ipynb notebook to see the entire analysis from start to finish.

## **License**

This project is licensed under the MIT License. See the LICENSE file for more details.
# ChatGPT Customer Review Sentiment Analysis

Project Overview:
This project analyzes ChatGPT customer reviews using Python and Natural Language Processing (NLP) to understand customer satisfaction, identify feedback patterns, and uncover potential areas for product improvement.

Objectives:
- Classify customer reviews into positive, negative, and neutral sentiments.
- Calculate sentiment polarity and subjectivity.
- Compare customer ratings with written sentiments.
- Extract frequently occurring keywords and phrases.
- Identify potential product strengths and customer pain points.

Tools and Technologies:
- Environment: Google Colab
- Programming Language: Python
- Data Analysis: Pandas, NumPy
- NLP: TextBlob, NLTK, Scikit-learn
- Visualization: Matplotlib, Seaborn, WordCloud

Dataset:
The dataset contains customer review information, including:
- Review ID
- Review Text
- Rating
- Review Date

Project Methodology:
1. Data Preparation
- Loaded and explored the dataset.
- Standardized column names and data types.
- Handled missing values and duplicate records.

2. Text Preprocessing
- Converted text to lowercase.
- Removed URLs, special characters, and unnecessary spaces.
- Applied standard and custom stopword filtering.

3. Sentiment Analysis
- Calculated polarity (-1 to +1) and subjectivity (0 to 1) using TextBlob.
- Classified reviews into positive, negative, and neutral categories.
- Compared sentiment scores with customer ratings.

4. Keyword and Phrase Extraction
- Extracted frequently occurring keywords using Counter.
- Removed generic terms such as "app" and "ChatGPT" using custom stopwords.
- Performed bigram and trigram analysis using CountVectorizer to improve contextual understanding.

5. Data Visualization
- Sentiment distribution pie and bar charts.
- Polarity and subjectivity histograms.
- Polarity vs. subjectivity scatter plot.
- Customer rating comparison.
- Positive and negative keyword frequency charts.
- Positive and negative word clouds.

Key Findings:
- Frequently occurring positive terms such as "good" and "best" indicate favorable customer experiences.
- Negative terms such as "wrong" and "bad" highlight potential concerns requiring further investigation.
- Generic product-related words appeared across both sentiment categories, demonstrating the need for custom stopwords.
- Positive phrases such as "game changer" appeared in negatively classified reviews, highlighting the presence of mixed sentiments.
- Keyword frequency alone does not determine sentiment, emphasizing the importance of contextual analysis.

Business Recommendations:
- Investigate recurring complaints related to response accuracy and reliability.
- Identify and maintain frequently appreciated product features.
- Monitor customer ratings alongside written feedback.
- Implement aspect-based sentiment analysis for more specific customer insights.

Limitations and Future Scope:
TextBlob may struggle with sarcasm, multilingual reviews, and mixed sentiments. Future improvements include:
- Aspect-Based Sentiment Analysis (ABSA).
- VADER and transformer-based sentiment models.
- TF-IDF keyword extraction.
- Topic modeling.
- Interactive sentiment analysis dashboards.

How to Run:
1. Open the project notebook in Google Colab.
2. Upload the customer review dataset.
3. Install the required Python libraries.
4. Execute the notebook cells sequentially.
5. Explore the sentiment analysis results and visualizations.

Skills Demonstrated:
Python | Exploratory Data Analysis | Data Cleaning | NLP | Sentiment Analysis | Text Mining | Feature Extraction | Data Visualization | Business Analytics

Conclusion:
This project demonstrates how NLP and data analytics can transform unstructured customer feedback into meaningful business insights, supporting customer satisfaction monitoring and data-driven product improvements.

Author
Suchita Muthukrishnan

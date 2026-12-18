**Kindle Review Sentiment Analysis**

Project Description
This project performs binary sentiment analysis on Amazon Kindle Store product reviews. It uses the review text to classify each review as positive (1) or negative (0) based on its rating.

The notebook follows a traditional machine-learning text-classification workflow:
1. Load and inspect the Kindle review dataset.
2. Handle missing and invalid review records.
3. Convert ratings into binary sentiment labels.
4. Clean and normalize review text.
5. Remove HTML, URLs, special characters, and English stopwords.
6. Apply word lemmatization.
7. Split the data into training and testing sets.
8. Convert text into numerical features using Bag of Words (CountVectorizer) and TF-IDF.
9. Train Multinomial Naive Bayes models using both feature representations.
10. Evaluate the models using accuracy, confusion matrices, and classification reports.

Dataset
The project is based on a subset of Amazon Kindle Store reviews. The dataset description in the original notebook refers to Amazon product reviews collected between May 1996 and July 2014.

The notebook expects a dataset file in CSV, XLS, or XLSX format with these columns:
Column	Purpose
reviewText	The written review used for sentiment analysis
rating	The numeric rating used to create the sentiment label

Important: Some versions of the Amazon Kindle dataset use the column name overall instead of rating. If your file has overall, rename that column to rating before running the notebook, or update the notebook's required-column references accordingly.

Sentiment Labels
The notebook converts numeric ratings into two classes:
- Negative (0): rating below 3
- Positive (1): rating of 3 or higher
This means a rating of 3 is treated as positive in the current project logic.

Requirements
Install the required Python packages:
pip install pandas numpy scikit-learn nltk beautifulsoup4 lxml openpyxl
The notebook also downloads the NLTK resources used for English stopwords and WordNet lemmatization. An internet connection may be required the first time those resources are downloaded.

How to Run
1. Download or clone this project.
2. Place the Kindle review dataset in the same folder as the notebook.
3. Make sure the dataset contains reviewText and rating columns (see the dataset note above).
4. Open Kindle_Review_Sentiment_Analysis_Fixed.ipynb in Jupyter Notebook, JupyterLab, or Google Colab.
5. Run the notebook cells from top to bottom.
The notebook searches for common Kindle review filenames, including CSV and Excel files. If automatic detection does not find your dataset, set DATA_FILE in the dataset-loading cell to the dataset's full path.

Models and Evaluation
Two feature extraction methods are compared:
- Bag of Words (BOW): represents a review using word-count features.
- TF-IDF: represents words according to their importance within the review collection.
A separate Multinomial Naive Bayes classifier is trained for each representation. The notebook reports accuracy, confusion matrices, precision, recall, and F1-scores on the test set.

Project Structure
.
├── Kindle_Review_Sentiment_Analysis_Fixed.ipynb
├── all_kindle_review.csv   # Add your dataset here (example filename)
└── README.md

Notes
- Model performance depends on the dataset, its class balance, and the quality of the review text.
- The notebook uses an 80/20 train-test split with a fixed random seed for repeatability.
- The dataset is not included with this notebook; obtain it separately and follow its applicable license and usage terms.
Acknowledgement
The original notebook describes the dataset as Amazon product data from the Julian McAuley / UCSD Amazon product data collection. Please refer to the dataset provider for its data license and terms.

# SENTIMENT-ANALYSIS
*COMPANY*: CODTECH IT SOLUTIONS
*NAME*: ARYAN U S
*INTERN ID*: CTIS2401
*DOMAIN*: DATA ANALYSIS
*DURATION*: 6 WEEKS
*MENTOR*: NEELA SANTHOSH

##This project focuses on performing sentiment analysis on textual data using Natural Language Processing (NLP) and machine learning techniques. The study deliberately uses the 20 Newsgroups dataset, which is already available within the Python scikit-learn library. This choice makes the project unique while also avoiding dependency on external data sources or large CSV downloads.

The 20 Newsgroups dataset consists of thousands of real discussion posts collected from early internet forums, known as newsgroups. Each document belongs to a specific topic such as automobiles, space science, politics, or religion. For the purpose of sentiment analysis, selected topics were logically mapped to sentiment categories. Posts related to rec.autos and sci.space were treated as positive sentiment, as they generally contain neutral to optimistic discussions. On the other hand, posts from talk.politics.misc and talk.religion.misc were categorized as negative sentiment, as they often involve arguments, criticism, or emotionally charged language. This transformation allows the dataset to be effectively repurposed for sentiment classification.

The project begins with data loading using the built-in fetch_20newsgroups function, ensuring smooth execution in both Jupyter Notebook and Google Colab environments. The raw text data then undergoes preprocessing, which includes converting text to lowercase and removing punctuation and non-alphabetic characters. These steps help reduce noise and improve the quality of textual features used for modeling.

After preprocessing, the dataset is split into training and testing sets to evaluate the model’s generalization capability. The cleaned text is transformed into numerical features using TF-IDF (Term Frequency–Inverse Document Frequency) vectorization. TF-IDF is particularly effective for text analysis as it highlights important words while down-weighting frequently occurring but less informative terms.

For classification, a Logistic Regression model is used due to its efficiency and strong performance in high-dimensional text data. The trained model predicts sentiment labels on unseen data, and its performance is evaluated using accuracy, precision, recall, and F1-score. A confusion matrix is also visualized to clearly show correct and incorrect predictions.

To enhance interpretability, the project includes multiple visual diagrams. A sentiment distribution bar chart shows the balance between positive and negative documents. The confusion matrix provides insight into model accuracy, while word importance plots reveal the most influential words contributing to positive and negative sentiment predictions. These diagrams help bridge the gap between raw model output and human understanding.

Overall, this project demonstrates how NLP and machine learning can be applied to textual data to extract meaningful sentiment insights. By using a built-in and less commonly used dataset, the analysis remains robust, reproducible, and academically distinctive. The project successfully fulfills all objectives, including data preprocessing, model implementation, evaluation, visualization, and insight generation, making it suitable for academic submission and real-world text analytics applications.

# OUTPUT

mg width="570" height="441" alt="Image" src="https://github.com/user-attachments/assets/4a0baee6-9154-4dfc-9d93-a0a3bb876bd9" />

<img width="585" height="503" alt="Image" src="https://github.com/user-attachments/assets/ffaeac92-55b4-4029-96e4-8751f1bb4c34" />

<img width="591" height="391" alt="Image" src="https://github.com/user-attachments/assets/2f742f5d-8b4b-42ed-b8fe-ba3077b9a332" />

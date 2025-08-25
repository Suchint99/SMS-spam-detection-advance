SMS Spam Detection:-

This project is all about teaching a machine how to tell the difference between a normal SMS (Ham) and an annoying spam message. We’ve all seen those “Congratulations, you’ve won a prize!” texts, right? The goal here is to automatically spot them before they reach you.

What this project does;-
Cleans and prepares messages: removes numbers, punctuation, stopwords, and makes everything lowercase so the machine can understand better.
Turns words into numbers: using Bag of Words and TF-IDF, the messages are converted into features that machine learning models can work with.
Trains different models: Naive Bayes, Logistic Regression, and Random Forest are tested to see which one works best.
Tunes the model: uses GridSearchCV to adjust parameters and improve performance.
Evaluates performance: shows accuracy, confusion matrix heatmap, classification report, and ROC curve so you can see how well it’s doing.
Saves the best model: the chosen model is stored as spam_detection_model.pkl so it can be reused anytime.
Predicts new messages: you can pass in any SMS and the system will tell you if it’s spam or ham, along with probability scores.

Example in action:-
Message: "Congratulations! You've won a $1000 Walmart gift card."
Prediction: Spam
Probability: Ham: 0.05, Spam: 0.95

Why it’s useful:-
This project is a hands-on example of Natural Language Processing (NLP) and Machine Learning applied to a real-world problem. It’s not just theory — you can actually use this system to filter messages. Plus, it shows how to:
preprocess text data,

compare different ML models,

fine-tune them,

and deploy a working spam filter.

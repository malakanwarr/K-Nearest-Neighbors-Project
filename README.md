# K-Nearest Neighbors (KNN) Project

## Project Overview
This project explores the **K-Nearest Neighbors (KNN) algorithm**, a supervised machine learning method used for classification. The main objective is to predict the **target class** of observations based on a set of features in a given dataset.  

The dataset used in this project is artificial and contains multiple numerical features along with a **TARGET CLASS** label, which we aim to predict.

---

## Methodology

### 1. Data Exploration
The first step involved examining the dataset to understand the distributions of features and potential relationships between them. Visualization techniques, such as pairplots, were used to observe how the features correlate with the target class.

### 2. Data Preprocessing
Since KNN relies on distance calculations between data points, all features were **standardized** to ensure that each feature contributed equally to the distance metric. Standardization scaled the features to have a mean of zero and a standard deviation of one.

### 3. Train-Test Split
The dataset was split into **training** and **testing** sets to evaluate model performance. The training set was used to fit the KNN model, while the testing set was used to assess its predictive accuracy.

### 4. Model Training
A KNN classifier was trained on the standardized training data. Initially, a small number of neighbors was chosen to observe the model's behavior and obtain baseline performance.

### 5. Model Evaluation
The model's predictions on the test set were evaluated using a **confusion matrix** and **classification report**. These metrics provided insight into the model's accuracy, precision, recall, and overall effectiveness in classifying the target classes.

### 6. Choosing the Optimal K
To determine the best number of neighbors (K) for the model, the **elbow method** was used. Different K values were tested, and the classification error rate was monitored. This step helped identify the K value that minimized classification errors and optimized model performance.

### 7. Model Retraining
The model was retrained using the optimal K value derived from the elbow method. Its performance was then re-evaluated to confirm improved accuracy and balanced classification across both classes.

---

## Results and Conclusion

- Initial KNN models provided a **baseline accuracy of approximately 79%**.  
- Using the elbow method to select an optimal K improved model performance. With K = 38, the classifier achieved **an accuracy of 84%**, with well-balanced precision and recall for both classes.  
- The KNN algorithm successfully distinguished between the two target classes, demonstrating its effectiveness for classification tasks where feature similarity indicates class membership.  
- This project highlights the importance of **data preprocessing**, **parameter tuning**, and **evaluation metrics** in building an effective KNN classifier.

**Key Takeaways:**
1. Standardizing features is critical for distance-based algorithms like KNN.  
2. The choice of K has a significant impact on model performance.  
3. Confusion matrices and classification reports are valuable for assessing classifier effectiveness.  
4. KNN is intuitive and powerful for datasets where similar data points tend to belong to the same class.

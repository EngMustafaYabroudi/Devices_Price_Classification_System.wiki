# Project Description
This project consists of three main parts:

1. Python Project:

This section contains the Python code that utilizes machine learning for price prediction.
It might also include code for data processing and preparation.

2. Spring Boot Project:

This section includes a Spring Boot application that provides a REST API to access the price prediction functionalities.
Interestingly, the endpoints are built using the Flask framework within the Spring Boot application.

3. Machine Learning Project:

This section encompasses the models trained using machine learning techniques for price prediction.
Common machine learning models used for this purpose include linear regression, random forests, and neural networks.
The following diagram illustrates the interaction between these components:

### Python Project (Machine Learning) 
 Data Processing & Preparation
 Prediction Model 
API (Flask)
### Spring Boot Project (REST API) 
  Clients (Web Applications, Mobile Apps)
## Documentation of Data Processing Steps for Devices Price Classification System

**Introduction:**

This documentation provides a step-by-step guide on the data processing procedures followed in the Devices Price Classification System. These steps aim to clean and prepare the data for machine learning modeling.

**Steps:**

**1. Handling Missing Values:**

* Techniques like **imputation** and **deletion** were employed to address missing data points.

**2. Displaying Information about the Dataset:**

* Essential information about the dataset was displayed, including:
    * Number of observations.
    * Number of features.
    * Types of features (numerical or categorical).

**3. Summary Statistics of the Training Dataset:**

* Descriptive statistics were calculated for the training dataset, such as:
    * Mean.
    * Median.
    * Standard deviation.
    * Minimum.
    * Maximum.

**4. Correlation of Attributes:**

* The correlation of attributes was analyzed to understand the relationships between features.

**5. Outlier Analysis of Non-Categorical Data:**

* Outliers in non-categorical data were identified and treated.

**6. Correlation between Attributes and Price Range:**

* The correlation between attributes and price range was analyzed to understand the impact of each feature on the price range.

**7. Data Visualization:**

* Data visualization techniques like **histograms** and **scatterplots** were used to gain a better understanding of the data.

**8. Drawing a Flowchart:**

* A flowchart was created to illustrate the data processing steps.

**Data Processing Outputs:**

* A clean and ready-to-use dataset for modeling.
* A better understanding of the data and the relationships between features.
* Information about outliers and price range.
* Data visualizations for better comprehension.

## Implementation of Machine Learning Algorithms for Price Prediction

documentation presents the implementation of various machine learning algorithms for the task of price prediction. The algorithms explored include:

* Logistic Regression
* Decision Tree (Gini Impurity)
* Decision Tree (Entropy)
* Random Forest
* K-Nearest Neighbors (KNN)
* Naive Bayes
* Support Vector Machine (SVM)
* Gradient Boosting Classifier (GBC)
* XGBoost

The performance of each algorithm was evaluated using the confusion matrix and accuracy metrics. Ultimately, **SVM** emerged as the best-performing algorithm for the given dataset.

## Simplified Explanation of SVM Analysis for Price Prediction

**1. Introduction:**

* Support Vector Machine (SVM) is a powerful machine learning algorithm that can be used for price prediction.
* This documentation aims to explain how SVM can be used for price prediction in simple terms.

**2. Exploratory Data Analysis (EDA):**

* EDA is a technique to understand the data better.
* The top 8 features for price prediction were identified using EDA.
* EDA results show the distribution of data for each feature.

**3. Distribution of Predicted Classes:**

* A bar chart shows the number of predicted points for each class.
* A pie chart shows the percentage of predicted points for each class.

**4. Classification Report:**

* The classification report shows the accuracy of SVM in classifying points.
* Performance metrics include recall, precision, and F1-score.

**5. Linear Discriminant Analysis (LDA):**

* LDA is a technique to improve SVM performance.
* LDA results show how the data is better separated between classes.

**6. Visualizing Training Set Results:**

* Scatter plots show the distribution of points in the feature space.
* Density plots show the concentration of points in the feature space.

**7. Visualizing Test Set Results:**

* The same methods used for the training set are used to visualize the test set results.

**8. Saving the Model:**

* The trained SVM model is saved on disk for later use.

**9. Conclusion:**

* The key findings of SVM are summarized.
* The strengths and weaknesses of SVM are discussed.
* Improvements for SVM are suggested.



## API Documentation - Flask

**1. Introduction:**

This documentation provides information about the API developed using Flask. This document aims to help developers understand how to use the API and integrate it into their applications.

**2. Endpoints:**

* **POST /predict:**
    * **Description:** Use this endpoint to predict the price based on data features.
    * **Request:**
        * **Request type:** POST
        * **URL path:** /predict
        * **Request body:** JSON containing data features.
        * **Example request body:**

        ```json
        {
          "feature1": 12.34,
          "feature2": "12",
          "feature3": 1,
          ...
          "featureN": 3
        }
        ```
    * **Response:**
        * **Response type:** JSON
        * **Response content:**
            * **predictedPrice:** The predicted price.
            * **Example response JSON:**

            ```json
            {
              "predictedPrice": 3
            }
            ```

**3. Testing the API:**

The API can be tested using tools like Postman .


## Spring Boot Project for Device Price Prediction

This project utilizes Spring Boot to create a RESTful API for predicting device prices. Here's a breakdown of the key components:

**1. Entities:**

* **Device:** This entity models a device in your system. It likely contains attributes that describe the device's specifications, such as brand, model, memory, etc.

**2. Repositories:**

* **DeviceRepository:** This interface interacts with the database to manage Device entities. It provides methods for CRUD (Create, Read, Update, Delete) operations on devices.

**3. Services:**

* **DeviceService:** This service layer handles business logic related to devices. It interacts with the DeviceRepository to perform operations like fetching specific devices or adding new ones.

**4. Controllers:**

* **DeviceController:** This controller class handles incoming HTTP requests related to devices. It maps these requests to appropriate methods within the service layer.

**5. Endpoints:**

The API offers several functionalities:

* **GET /api/devices:** Retrieves a list of all devices stored in the system.
* **GET /api/devices/{id}:** Retrieves details of a specific device by its unique identifier.
* **POST /api/devices:** Creates a new device entry in the system by accepting device specifications in the request body.
* **POST /api/predict/{deviceId}:** This endpoint is the core of the price prediction functionality. It takes the ID of a device as input:
    * **Calls an external Python API:** Likely a pre-trained machine learning model, this Python API receives the device specifications and predicts the price.
    * **Saves the predicted price:** The retrieved price is then stored within the corresponding Device entity in the database. This demonstrates good practice by integrating the prediction into your system's data.
    * **Transaction Management:** This endpoint should ideally implement transaction management to ensure data consistency. If the price prediction fails, the entire operation (adding the price to the device entity) should be rolled back to maintain data integrity.

**Overall, this Spring Boot project demonstrates the creation of a RESTful API for managing devices and leveraging an external Python API for price prediction.**

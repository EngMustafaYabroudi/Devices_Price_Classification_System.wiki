###Project Description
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
          "feature2": "value2",
          "feature3": true,
          ...
          "featureN": 100
        }
        ```
    * **Response:**
        * **Response type:** JSON
        * **Response content:**
            * **predictedPrice:** The predicted price.
            * **Example response JSON:**

            ```json
            {
              "predictedPrice": 1099.99
            }
            ```

**3. Testing the API:**

The API can be tested using tools like Postman .




## Spring Boot Project Documentation

This document describes a Spring Boot project designed to interact with a Python service for price prediction.

### 1. Entities

* **Device:**
    * This entity represents a test case used for price prediction.
    * **Attributes:**
        * **id (Long):** Unique identifier for the test case (primary key). (Auto-generated)
        * **deviceId (Long):** The ID of the device for which the price is predicted.
        * **predictedPrice (Double):** The predicted price received from the Python service.
        * **timestamp (LocalDateTime):** The timestamp of the prediction. (Automatically populated)

### 2. Endpoints

**2.1 POST Endpoints:**

* **POST /api/test-cases:**

    * This endpoint creates a new test case and calls the Python service for price prediction.
    * **Request Body:**
        * A JSON object representing the new test case with the following attribute:
            * **deviceId (Long):** Required. The ID of the device for which the price prediction is needed.
    * **Response:**
        * A JSON object representing the newly created test case with its generated ID, predicted price, and timestamp.
        * Example response:

        ```json
        {
          "id": 1,
          "deviceId": 123,
          "predictedPrice": 1099.99,
          "timestamp": "2024-04-09T14:28:00"
        }
        ```

**2.2 Error Handling:**

* The endpoint should handle potential errors during interaction with the Python service. 
* In case of errors, the endpoint should return appropriate HTTP status codes (e.g., 500 Internal Server Error) with a descriptive error message.

### 3. Dependencies

This project utilizes libraries like Spring MVC for REST API development and potentially a library for interacting with the Python service (depending on the chosen communication method). The specific libraries and versions will be listed in the project's pom.xml or build.gradle file.

### 4. Running the Application

1.  **Prerequisites:**
    * Ensure you have Java and Maven (or Gradle) installed on your system.
2.  **Clone the project:**
    * Clone the project repository from Github using `git clone https://<github_username>/<repository_name>.git`
3.  **Build and run the application:**
    * Navigate to the project directory.
    * Run `mvn clean install` (for Maven) or `./gradlew build` (for Gradle) to build the project.
    * Run the application using `mvn spring-boot:run` (for Maven) or `./gradlew bootRun` (for Gradle).

### 5. Testing the Endpoints

You can test the functionality of the endpoints using tools like Postman or curl. 

*  **Example using curl:**

```bash
curl -X POST http://localhost:8080/api/test-cases -H "Content-Type: application/json" -d '{"deviceId": 123}'
```

This command sends a POST request to the `/api/test-cases` endpoint with the device ID 123 in the request body. The response will contain the details of the newly created test case, including the predicted price.

**Note:** Replace `localhost:8080` with the actual URL of your Spring Boot application if running on a different port.

This documentation provides a basic overview of the Spring Boot project.  For further details and configuration specifics, refer to the project's source code and any additional documentation files included within the repository.

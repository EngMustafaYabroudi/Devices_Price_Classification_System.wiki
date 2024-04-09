## Spring Boot Project Documentation

This document describes a Spring Boot project designed to interact with a Python service for price prediction.

### 1. Entities

* **TestCase:**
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

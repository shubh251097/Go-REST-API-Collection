# Go-REST-API-Collection
# Go REST API – Postman API Testing Project

## Project Overview

This project demonstrates REST API testing using **Postman** with the GoREST public API.

The collection covers CRUD (Create, Read, Update, Delete) operations on user resources. It is designed to practise API request execution, response validation, authentication and HTTP methods.

## Tools & Technologies

- **API Testing Tool:** Postman
- **API Type:** REST API
- **Data Format:** JSON
- **Protocol:** HTTPS
- **HTTP Methods:** GET, POST, PATCH, DELETE
- **API Documentation:** [GoREST API](https://gorest.co.in/)

## Base URL

`https://gorest.co.in/public/v3`

## API Requests Covered

| Test Case | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| GET Users | GET | `/users?page[size]=60` | Retrieve a list of users |
| GET Single User | GET | `/users/{user_id}` | Retrieve details of a specific user |
| POST Users | POST | `/users` | Create a new user |
| PATCH Users | PATCH | `/users/{user_id}` | Update an existing user's details |
| DELETE Users | DELETE | `/users/{user_id}` | Delete a user |

## API Testing Scenarios

### 1. GET Users
- Verify that the API returns the user list.
- Validate the HTTP status code.
- Verify the response body and user details.
- Validate the response structure.
- Check pagination functionality.

### 2. GET Single User
- Verify user details using a valid user ID.
- Test with an invalid user ID.
- Test with a non-existing user ID.
- Validate the response data.

### 3. POST Users
- Create a new user with valid details.
- Verify successful user creation.
- Validate the generated user ID.
- Test missing mandatory fields.
- Test invalid email formats.
- Test duplicate email addresses.
- Verify authentication handling.

**Sample Request Body:**

```json
{
  "name": "Aarav Sharma",
  "email": "aarav.sharma@example.com"
}
```

### 4. PATCH Users
- Update an existing user's name.
- Verify the updated details.
- Test with an invalid user ID.
- Test with missing or invalid authentication.
- Verify that unchanged fields remain unchanged.

**Sample Request Body:**

```json
{
  "name": "Aarav Sharma"
}
```

### 5. DELETE Users
- Delete an existing user.
- Verify the deletion response.
- Attempt to retrieve the deleted user.
- Test deletion with an invalid user ID.
- Verify authentication and authorization.

## Authentication

The POST, PATCH and DELETE requests use Bearer Token authentication.

Add your GoREST access token in the Authorization header:

`Authorization: Bearer YOUR_TOKEN`

Replace `YOUR_TOKEN` with your valid personal access token. Never commit a real token to a public GitHub repository.

## How to Run This Project

1. Install [Postman](https://www.postman.com/downloads/).
2. Clone or download this GitHub repository.
3. Open Postman.
4. Click **Import**.
5. Select the exported `Go REST API.postman_collection.json` file.
6. Add your Bearer Token for authenticated requests.
7. Execute the API requests.
8. Validate the status code, response body, headers and response time.

## Expected Learning Outcomes

- Understanding REST API architecture.
- Working with HTTP methods.
- Performing CRUD operations.
- Understanding JSON request and response bodies.
- Working with Bearer Token authentication.
- Performing positive and negative API testing.
- Validating API responses.
- Organizing API collections in Postman.
- Managing API testing projects using Git and GitHub.

## Repository Structure

```text
Go-REST-API/
│
├── Go REST API.postman_collection.json
│
└── README.md
```

## Author

**Software Testing / QA Engineer**

This project is part of my hands-on learning and practice in REST API testing using Postman.
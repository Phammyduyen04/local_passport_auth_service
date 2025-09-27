
# Local Passport Authentication Service

This is a Node.js application that implements a local authentication service using Passport.js for user authentication. It allows users to register, log in, and access protected routes using local authentication strategies.

## Setup

### 1. **Install Dependencies**
Run the following command to install all required dependencies:
```bash
npm install
```

### 2. **Run the Application**
Start the application with:
```bash
node app.js
```
The app will be accessible at `http://localhost:3000`.

---

## Postman Test Cases

### 1. **Register (POST /register)**
To register a new user, send a `POST` request to `/register` with the following body:

**Request:**
- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/register`
- **Body (raw JSON)**:
  ```json
  {"username": "admin", "password": "12345"}
  ```

**Expected Response:**
- **Status Code**: 201 Created
- **Body**: Confirmation message indicating successful registration.

**Example Response**:
```json
{
  "message": "User registered successfully"
}
![alt text](image.png)
```

---

### 2. **Login (POST /login)**
To log in, send a `POST` request to `/login` with the following body:

**Request:**
- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/login`
- **Body (raw JSON)**:
  ```json
  {"username": "admin", "password": "12345"}
  ```

**Expected Response:**
- **Status Code**: 200 OK
- **Body**: Confirmation message with a session cookie.

**Example Response**:
```json
{
  "message": "Logged in successfully"
}
![alt text](image-1.png)
```
---

## Conclusion

The `local_passport_auth_service` project implements local authentication using Passport.js. Use the above Postman test cases to test registration and login.

If you have any issues or questions, feel free to check the routes and models defined in the project.

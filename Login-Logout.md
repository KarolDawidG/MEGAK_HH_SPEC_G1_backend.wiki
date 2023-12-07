# Login and Logout endpoints

## Login
### Endpoint description
Using this enpoint to authenticate and log in an User.<br/>

### Method and URL
```
POST /auth/login
```

### Request Body
```typescript
{
  "email": string; // User email string
  "password": string;  // User password string
}
```

### Request Response
Deppending on login result, this endpoint can return one of the following:
* If Login Data was **incorrect**:
```typescript
{
  "message": string; // Error message content
  "error": string; // Error type
  "statusCode": number; // Response status code
}
```
* If Login Data was **correct**:
```typescript
User {
 "id": string; // User unique ID
 "email": string; // User unique Email address
 "createdAt": string; // User creation timestamp
 "registeredAt": string; // User registration timestamp
 "isActive": boolean; // User registered state
 "role": number; // User role (0=student, 1=HR, 2=Admin)
 "token": string; // User login token
}
```

### Usage exmaple
* **URL**: /auth/login
* **Method**: POST
* **Request Body**: 
```JSON
{
  "email": "example@email.com",
  "password": "example_password_123"
}
```
* [Successful login] **Response**:
```JSON
{
    "id": "1",
    "email": "admin@admin.com",
    "createdAt": "2023-10-10T08:10:00.000Z",
    "registeredAt": "2023-12-05T19:33:38.000Z",
    "isActive": true,
    "role": 2,
    "token": "2c431422-02da-4774-982f-e1e76f110672"
}
```
* [Login failed] **Response**:
```JSON
{
    "message": "Podane dane logowania są nieprawidłowe. Sprawdź poprawność adresu email i hasła.",
    "error": "Unauthorized",
    "statusCode": 401
}
```

## Logout Endpoint
Using this endpoint you can log out an User
# Changing user password
With this API you comes with three endpoints pointed to change user password.

## Change Password - Send Message.
### Endpoint description
Using this endpoint you can send an user a link to password change page.

### Method and URL
```
POST /user/change-password
```

### Request Body
```typescript
{
  "email": string; // User email string
}
```

### Request Response
If mail was sent sucessfull, returns only status 200.
Otherwise it will return an error message
```typescript
{
    "message": string, // error message
    "error": string, // error type
    "statusCode": 400 // status code
}
```
### Usage exmaple
* **URL**: /user/change-password
* **Method**: POST
* **Request Body**: 
```JSON
{
  "email": "example@email.com",
}
```
* [Successful] **Response**: Status code 200
* [No such user] **Response**:
```JSON
{
  "message": "Nie znaleziono użytkownika o podanym adresie e-mail.",
  "error": "Bad Request",
  "statusCode": 400
}
```
> [!warning]
> There is more than one error message, content of the error message can by different depending on situation

## Change Password - Password change link
### Endpoint description
Using this endpoint you can setup new password based on data in link from email message.
> [!important]
> This endpoint base on data from link generated in upper endpoint.

### Method and URL
```
POST /user/new-password
```

### Request Body
```typescript
{
  "id": string;, // user Id - Comes from the link in the email
  "token": string; // user auth token - Comes from the link in the email
  "password": string; // user new password
}
```

### Request Response
If password change was successful it will only return status code 200

### Usage exmaple
* **URL**: /user/new-password
* **Method**: POST
* **Request Body**: 
```JSON
{
  "id": "1",
  "token": "1234-1234-1234-1234",
  "password": "examplePaSsWoRd34@",
}
```
* [Successful] **Response**: Status code 200
* [No such user] **Response**:
```JSON
{
  "message": "Nie znaleziono użytkownika o podanym adresie e-mail.",
  "error": "Bad Request",
  "statusCode": 400
}
```
> [!warning]
> There is more than one error message, content of the error message can by different depending on situation

## User Self change password
### Endpoint description
Using this endpoint you can allow user to change password by him self, from account details level.

### Method and URL
```
POST /user/change-self-password
```
> [!note]
> After password change user will be loged out from application.

### Request Body
```typescript
{
  "password": string; // user current password
  "newPassword": string; // user new password
  "repeatNewPassword": string; // user repeated new password for validation purposes
}
```

### Request Response
If password was change successful, this endpoint will send an email with information about password change. If changing will fail on one of the level's it will return error message
```typescript
{
    "message": string; // error message
    "statusCode": number; // status code
}
```

### Usage exmaple
* **URL**: /user/change-self-password
* **Method**: POST
* **Request Body**: 
```JSON
{
    "currentPassword": "admin1",
    "newPassword": "admin",
    "repeatNewPassword": "admin"
}
```
* [Successful] **Response**: 
```JSON
{
    "message": "Zostałeś pomyślnie wylogowany z aplikacji."
}
```
* [Failed] **Response**:
```JSON
{
    "message": "Internal Server Error",
    "statusCode": 500
}
```
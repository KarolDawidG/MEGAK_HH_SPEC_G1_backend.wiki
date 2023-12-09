# Add user to database
This API comes with two ednpoints to add special users (HR and admins).

### Required role
> Admin

## Add HR
### Endpoint description
This endpoint is used to create a new HR user with profile. Same as student account, this one must be activated using registration link from email message.

### Method and URL
```
POST /user/add-hr
```

### Request Body
```typescript
{
  email: string, // User email address
  fullName: string, // User full name (first + last)
  company: string, // User company
  maxReservedStudents: number // Number of maximum users with can be add to conversation
}
```

### Request Response
```typescript
{
  User: {
    id: string, // User ID
    email: string, // User email address
    token: string, // User token
    isActive: boolean, // Account activation status
    role: number, // User role
    pwdHash: string, // User password hash
  },
  HrProfile {
    id: string, // Profile ID
    userId: string, // User ID
    fullName: string, // User fullname
    maxReservedStudents: number, // Number of maximum users with can be add to conversation
    companyName: string, // User company name
  }
}
```

### Usage exmaple
* **URL**: /user/add-hr
* **Method**: POST
* **Request Body**: 
```JSON
{
  "email": "example@email.com",
  "fullName": "John Example",
  "company": "Example Company SA",
  "maxReservedStudents": 10
}
```
* **Response**:
```JSON
{
  "User": {
    "id": "U1234-1234-1234-1234",
    "email": "example@email.com",
    "token": "412412420125mdfaiofa4a25",
    "isActive": false,
    "role": 1,
    "pwdHash": "",
  },
  "HrProfile": {
    "id": "P1234-1234-1234-1234",
    "userId": "U1234-1234-1234-1234",
    "fullName": "John Example",
    "maxReservedStudents": 10,
    "companyName": "Example Company SA",
  }
}
```


## Add Admin
### Endpoint description
This endpoint is used to create a new administrator user. Same as student account, this one must be activated using registration link from email message.

### Method and URL
```
POST /user/add-admin
```

### Request Body
```typescript
{
  "email": string, // User email address
}
```

### Request Response
```typescript
{
  User: {
    id: string, // User ID
    email: string, // User email address
    token: string, // User token
    isActive: boolean, // Account activation status
    role: number, // User role
    pwdHash: string, // User password hash
  }
}
```

### Usage exmaple
* **URL**: /user/add-admin
* **Method**: POST
* **Request Body**: 
```JSON
{
  "email": "example@email.com"
}
```
* **Response**:
```JSON
{
  "User": {
    "id": "U1234-1234-1234-1234",
    "email": "example@email.com",
    "token": "412412420125mdfaiofa4a25",
    "isActive": false,
    "role": 2,
    "pwdHash": "",
  }
}
```


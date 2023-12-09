# Register User
User cannot create an accout by himself, only admins can add new users to system. However every user need to activate their accounts with link sent them by email.

### Method and URL
```
POST /user/register
```

### Request Body
```typescript
{
  "password": "1234", // User Password
  "id": "5844ce49-13e4-4940-92bb-7e16c873cd60", // Comes with activation link
  "token": "c572ef7f-39f7-4ee2-af29-49c559c44a14" // Comes with activation link
}
```

### Request Response
This endpoint returns only status 200 or standard error message if something went wrong.


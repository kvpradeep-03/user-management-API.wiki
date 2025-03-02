## Base URL
```
https://user-management.zeal.wtf/api/
```

## Database setup

#### At the root of the project directory, create a configuration file (e.g., config.json) to store database connection details and other necessary credentials.

##### Example `config.json` File:

```
{
    "database": "your_database_name",
    "username": "your_username",
    "password": "your_password",
    "server": "your_server",
    "email_api_key": "your_api_key"
}
```

## Signup API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```

### Request
```
POST /auth/signup
```
### Form Data

| Attribute | Description |
| -------- | ------- |
| `Username` | Any username without space and must be alpha numeric. some symbols are allowed |
| `Email` | Email id of user to which verification is sent. Must be valid one |
| `Password` | Any password greater than 8 characters |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Signup success and verification email sent |
| 400 | Bad request Format or Not all attributes are available |
| 409 | User already exist |

#### Response Examples
##### 200 Ok
```
{
    "message": "Signup success",
    "userid": 10
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 409 Conflict
```
{
    "error": "User already exists"
}
```




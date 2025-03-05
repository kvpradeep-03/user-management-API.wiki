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

### Note
During signup, a verification email is sent to the user, which must be verified before logging in.

## Login API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```
### Request
```
POST /auth/login
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `username` | username of the registered user |
| `password` | Password provided by the user |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Login Ok, `token` should be retuned in response |
| 400 | Bad request format or not all attributes are provided. |
| 406 | Something is wrong check response for error message |
### Note
To all the subsequent requests that perform CURD on Notes and Folder, you should pass the `access_token` over your header like the following
```
Authorization: Bearer <access_token>
```
##### Example:
```
Authorization: Bearer a.3f8f961077b54e0e76251dafd678qw34af00adf7d4418b2524bc2334fb1938f1
```
#### Response Examples
##### 200 Ok
```
{
    "message": "Login success",
    "token": "342a1a3479dd29f0086a511f759ce29c24042e363d88fa6230c10e2178d3f478"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 406 Conflict
```
{
    "error": "Password mismatch"
}
```

## Refresh Access API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```
### Request
```
POST /auth/refresh
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| refresh_token | \<refresh_token_acquired_during_login\> |
### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Refresh access is successful, `token` should be returned in response. |
| 400 | Bad request format or not all attributes are provided. |
| 406 | Something is wrong. Check response for error message. |

#### Response Examples
##### 200
```
{
    "message": "Refresh success",
    "tokens": {
        "access_token": "a.8ef9af14a9faac0dce6f4b0c7ae4ce59f9c4e636474c39327f566f85892fdf36",
        "valid_for": 7000,
        "refresh_token": "d.0276f61e6ebb8e4e0b026f1ab1618467",
        "reference_token": "r.530894e2a2325fd9288c9daf1410d905017d36b95a79d2f0c1967af7d193ef93",
    }
}
```
##### 406
```
{
    "error": "Detailed error message"
}
```
##### 400
```
{
    "error": "Bad request"
}
```

## Logout API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```
### Request
```
POST /auth/logout
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `username` | username of logged user |
| `Bearer Token` | Need to provide the access token as a bearer token which generated during the login |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Login Ok, `token` should be retuned in response |
| 400 | Bad request format or not all attributes are provided. |
| 403 | Expired token |

#### Response Examples
##### 200 Ok
```
{
    "message": "Logout Success"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 406 Conflict
```
{
    "error": "Unauthorized"
}
```

## Update User API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```

### Request
```
POST /auth/update
```
### Form Data

| Attribute | Description |
| -------- | ------- |
| `Id` | Id of the updating user |
| `Username` | Any username without space and must be alpha numeric. some symbols are allowed |
| `Email` | Email id of user to which verification is sent. Must be valid one |
| `Password` | Any password greater than 8 characters |
| `Bearer Token` | Need to provide the access token as a bearer token which generated during the login |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | User update success |
| 400 | Bad request Format or Not all attributes are available |
| 409 | User already exist |

#### Response Examples
##### 200 Ok
```
{
    "message": "Account Updation Success",
    "updated data": {
        "id": "12",
        "username": "unknown_user",
        "email": "unknownuser@gmail.com"
    }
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

### Note
After an update, the user must login again.


## Get Specific User API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```

### Request
```
POST /auth/getuser
```
### Form Data

| Attribute | Description |
| -------- | ------- |
| `Id` | Id of the user |
| `Bearer Token` | Need to provide the access token as a bearer token which generated during the login |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Fetched specific user |
| 400 | Bad request Format or Not all attributes are available |
| 403 | Expired token |

#### Response Examples
##### 200 Ok
```
{
    "id": "12",
    "username": "unknown_user",
    "email": "unknown_user@gmail.com",
    "active": "1"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 403 Conflict
```
{
    "error": "Expired token"
}
```

## Get all Users API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```

### Request
```
POST /auth/getuser
```
| Attribute | Description |
| -------- | ------- |
| `Bearer Token` | Need to provide the access token as a bearer token which generated during the login |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Fetched all users |
| 400 | Bad request Format or Not all attributes are available |
| 403 | Expired token |

#### Response Examples
##### 200 Ok
```
{
    "users": [
        {
            "id": "4",
            "username": "username",
            "email": "new_email",
            "active": "1",
            "signup_time": "2025-02-26 13:26:16"
        },
        {
            "id": "7",
            "username": "developer_pro2",
            "email": "thechronicles5555@gmail.com",
            "active": "1",
            "signup_time": "2025-02-28 08:06:51"
        },
        {
            "id": "8",
            "username": "pradeep_dev",
            "email": "thechronicles5555@gmail.com",
            "active": "1",
            "signup_time": "2025-02-28 09:39:38"
        },
        {
            "id": "12",
            "username": "unknown_user",
            "email": "unknown_user@gmail.com",
            "active": "1",
            "signup_time": "2025-03-05 19:33:21"
        }
    ]
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 403 Conflict
```
{
    "error": "Expired token"
}
```

## Delete API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```
### Request
```
POST /auth/delete
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `username` | username of logged user |
| `Bearer Token` | Need to provide the access token as a bearer token which generated during the login |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Login Ok, `token` should be retuned in response |
| 400 | Bad request format or not all attributes are provided. |
| 403 | Expired token |

#### Response Examples
##### 200 Ok
```
{
    "message": "Account Deletion Success"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```

##### 406 Conflict
```
{
    "error": "Unauthorized"
}
```
















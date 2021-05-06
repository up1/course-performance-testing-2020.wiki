## Backend

### 1. Register APIs

http://128.199.231.203:4000/users/register

Body
```
{
    "firstName": "somkiat",
    "lastName": "pui",
    "username": "somkiat",
    "password": "mypass"
}
```

response
```
{
    "message": "Registration successful"
}
```

### 2. Login
http://128.199.231.203:4000/users/authenticate

Body
```
{
    "username": "somkiat",
    "password": "mypass"
}
```

response
```
{
    "id": 2,
    "firstName": "somkiat",
    "lastName": "pui",
    "username": "somkiat",
    "createdAt": "2021-05-05T17:46:15.000Z",
    "updatedAt": "2021-05-05T17:46:15.000Z",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjIsImlhdCI6MTYyMDIzNjgxMywiZXhwIjoxNjIwODQxNjEzfQ.18S3l0NSADjxEH2IohlrvmKyBQWmZS28y8XcUzNxmWk"
}
```

### 3. Get user information by ID

http://128.199.231.203:4000/users/2

Header
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjIsImlhdCI6MTYyMDIzNjgxMywiZXhwIjoxNjIwODQxNjEzfQ.18S3l0NSADjxEH2IohlrvmKyBQWmZS28y8XcUzNxmWk
```

response
```
{
    "id": 2,
    "firstName": "somkiat",
    "lastName": "pui",
    "username": "somkiat",
    "createdAt": "2021-05-05T17:46:15.000Z",
    "updatedAt": "2021-05-05T17:46:15.000Z"
}
```

## JMeter read data from Environment variable
```
${__BeanShell( System.getenv("SERVER") )}
```

## Frontend
http://139.59.100.181:5000/

## Monitoring System
* [Frontend](http://188.166.238.151:3000/)
* [Backend](http://188.166.238.151:3000/)

Login
* user=admin
* password=admin

## Monitoring Testing with InfluxDB

* Server=http://188.166.238.151:8086
* Database=testing
* User=my-user
* Password=my-password

Every endpoint begins with '/api/'.

***



***

## Authentication:

### 'register' - POST

* name - string with length between 2 and 64
* email - email string with maximum length 255
* password - string with maximum length 255
* password_confirmation - string with maximum length 255 - must be the same as password

### 'login' - POST

* email - email string with maximum length 255
* password - string with maximum length 255

### 'logout' POST

nothing required

### 'session' GET

returns role of the user: 'admin|teacher|student'

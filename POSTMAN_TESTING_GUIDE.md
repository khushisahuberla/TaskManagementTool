# Postman API Testing Guide — TaskManagementToolss

## Base URL
```
http://localhost:7878
```

---

## All API Endpoints

| #  | Method | Endpoint                            | Purpose                  | Auth Required |
|----|--------|-------------------------------------|--------------------------|---------------|
| 1  | POST   | `/api/user_auth/register`           | Register a new user      | ❌ No         |
| 2  | POST   | `/api/user_auth/login`              | Login & get JWT token    | ❌ No         |
| 3  | POST   | `/api/user_auth/forgot_password`    | Send password reset email| ❌ No         |
| 4  | POST   | `/api/user_auth/reset_password`     | Reset password via token | ❌ No         |
| 5  | POST   | `/api/user_auth/logout`             | Logout (block JWT token) | ✅ Yes        |

---

## Before You Start

1. Make sure **MySQL** is running on `localhost:3306`
2. Create the database:
   ```sql
   CREATE DATABASE taskmanagementtool;
   ```
3. Start the project:
   ```
   cd e:\TaskManagementToolss\TaskManagementToolss
   mvn spring-boot:run
   ```
4. Wait until you see: `Started TaskManagementToolssApplication`

---

## Step-by-Step Postman Testing

---

### Step 1: REGISTER a New User

| Setting       | Value                                           |
|---------------|------------------------------------------------|
| **Method**    | `POST`                                          |
| **URL**       | `http://localhost:7878/api/user_auth/register`   |
| **Headers**   | `Content-Type` → `application/json`              |
| **Body type** | `raw` → `JSON`                                   |

**Body:**
```json
{
    "userName": "Khushboo",
    "userOfficialEmail": "khushboo@example.com",
    "password": "MyPassword123",
    "role": "ADMIN"
}
```

**Expected Response (200 OK):**
```json
{
    "token": "eyJhbGciOiJIUzM4NCJ9...<long JWT token>",
    "message": "user registered succesfully"
}
```

> 📋 **IMPORTANT:** Copy the `token` value — you'll need it for the Logout test.

**Available Roles you can use:**
`ADMIN`, `MANAGER`, `DEVELOPER`, `TESTER`, `SUPPORT`, `PRODUCTIONTEAM`, `DEVOPS`

**Screenshot guide — setting up in Postman:**
```
1. Open Postman → Click "+" to create new request
2. Change GET to POST
3. Paste URL: http://localhost:7878/api/user_auth/register
4. Go to "Headers" tab → Add:
     Key: Content-Type
     Value: application/json
5. Go to "Body" tab → Select "raw" → Select "JSON" from dropdown
6. Paste the JSON body above
7. Click "Send"
```

---

### Step 2: LOGIN

| Setting       | Value                                        |
|---------------|---------------------------------------------|
| **Method**    | `POST`                                       |
| **URL**       | `http://localhost:7878/api/user_auth/login`   |
| **Headers**   | `Content-Type` → `application/json`           |
| **Body type** | `raw` → `JSON`                                |

**Body:**
```json
{
    "userOfficialEmail": "khushboo@example.com",
    "password": "MyPassword123"
}
```

**Expected Response (200 OK):**
```json
{
    "token": "eyJhbGciOiJIUzM4NCJ9...<long JWT token>",
    "message": "Login successful"
}
```

> 📋 **IMPORTANT:** Copy this `token` — you need it for Logout and any future protected APIs.

**Error cases you can test:**
- Wrong email → returns `500` with `"User not found"`
- Wrong password → returns `500` with `"Invalid credential"`

---

### Step 3: FORGOT PASSWORD

| Setting       | Value                                                  |
|---------------|-------------------------------------------------------|
| **Method**    | `POST`                                                 |
| **URL**       | `http://localhost:7878/api/user_auth/forgot_password?email=khushboo@example.com` |
| **Headers**   | None required                                          |
| **Body**      | None required                                          |

**How to set up in Postman:**
```
1. Method: POST
2. URL: http://localhost:7878/api/user_auth/forgot_password
3. Go to "Params" tab → Add:
     Key: email
     Value: khushboo@example.com
4. Click "Send"
```

**Expected Response (200 OK):**
```
Reset password-Email sent overyour email
```

> ⚠️ **NOTE:** This will FAIL with a mail error unless you configure real SMTP credentials in `application.properties`. The email settings are currently placeholder values. To make it work:
> ```properties
> spring.mail.username=your-real-gmail@gmail.com
> spring.mail.password=your-gmail-app-password
> ```
> For testing purposes, it's OK if this returns a 500 error — it means the logic reached the email-sending step.

---

### Step 4: RESET PASSWORD

| Setting       | Value                                                  |
|---------------|-------------------------------------------------------|
| **Method**    | `POST`                                                 |
| **URL**       | `http://localhost:7878/api/user_auth/reset_password?token=YOUR_RESET_TOKEN&newPassword=NewPass456` |
| **Headers**   | None required                                          |
| **Body**      | None required                                          |

**How to set up in Postman:**
```
1. Method: POST
2. URL: http://localhost:7878/api/user_auth/reset_password
3. Go to "Params" tab → Add TWO params:
     Key: token        Value: <paste the reset token from the email or database>
     Key: newPassword   Value: NewPass456
4. Click "Send"
```

**Expected Response (200 OK):**
```
Password reset succesfully
```

> 💡 **TIP:** Since the email may not work, you can get the reset token directly from the MySQL database:
> ```sql
> SELECT reset_token FROM user_auth WHERE user_official_email = 'khushboo@example.com';
> ```
> Copy that token and use it in the request.

---

### Step 5: LOGOUT

| Setting       | Value                                         |
|---------------|----------------------------------------------|
| **Method**    | `POST`                                        |
| **URL**       | `http://localhost:7878/api/user_auth/logout`   |
| **Headers**   | `Authorization` → `Bearer <your-jwt-token>`   |
| **Body**      | None required                                 |

**How to set up in Postman:**
```
1. Method: POST
2. URL: http://localhost:7878/api/user_auth/logout
3. Go to "Authorization" tab:
     - Type: Bearer Token
     - Token: paste the JWT token from Step 1 or Step 2
   
   OR go to "Headers" tab → Add:
     Key: Authorization
     Value: Bearer eyJhbGciOiJIUzM4NCJ9...<your full token>
4. Click "Send"
```

**Expected Response (200 OK):**
```
Logged Out Successfully 
```

> After logout, the token is blocklisted. If you try to use the same token again for any protected API, you'll get a `401 Unauthorized`.

---

## Quick Test Sequence (Copy-Paste Ready)

Here's the fastest way to test all 5 endpoints in order:

### 1️⃣ Register
```
POST http://localhost:7878/api/user_auth/register
Content-Type: application/json

{
    "userName": "TestUser",
    "userOfficialEmail": "test@example.com",
    "password": "Test1234",
    "role": "ADMIN"
}
```

### 2️⃣ Login
```
POST http://localhost:7878/api/user_auth/login
Content-Type: application/json

{
    "userOfficialEmail": "test@example.com",
    "password": "Test1234"
}
```

### 3️⃣ Forgot Password
```
POST http://localhost:7878/api/user_auth/forgot_password?email=test@example.com
```

### 4️⃣ Reset Password (get token from DB first)
```
POST http://localhost:7878/api/user_auth/reset_password?token=<from-database>&newPassword=NewPass1234
```

### 5️⃣ Logout
```
POST http://localhost:7878/api/user_auth/logout
Authorization: Bearer <token-from-login>
```

---

## Register Users with Different Roles (Bonus Tests)

### Register as MANAGER
```json
{
    "userName": "ManagerUser",
    "userOfficialEmail": "manager@example.com",
    "password": "Manager123",
    "role": "MANAGER"
}
```

### Register as DEVELOPER
```json
{
    "userName": "DevUser",
    "userOfficialEmail": "dev@example.com",
    "password": "Dev12345",
    "role": "DEVELOPER"
}
```

### Register as TESTER
```json
{
    "userName": "TesterUser",
    "userOfficialEmail": "tester@example.com",
    "password": "Tester123",
    "role": "TESTER"
}
```

---

## Error Response Examples

| Scenario                    | Status | Response                       |
|-----------------------------|--------|--------------------------------|
| Register duplicate email    | 500    | `User already exist`           |
| Login wrong email           | 500    | `User not found`               |
| Login wrong password        | 500    | `Invalid credential`           |
| Forgot password wrong email | 500    | `user not found`               |
| Reset with invalid token    | 500    | `Invalid token`                |
| Reset with expired token    | 500    | `Token got expired`            |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Connection refused` | Make sure the app is running (`mvn spring-boot:run`) |
| `403 Forbidden` | The endpoint needs auth — add `Authorization: Bearer <token>` header |
| `500` on forgot_password | SMTP not configured — this is expected with placeholder email settings |
| `Cannot create database` | Run `CREATE DATABASE taskmanagementtool;` in MySQL first |
| Cannot connect to MySQL | Check `application.properties` — password is `2612`, update if yours is different |

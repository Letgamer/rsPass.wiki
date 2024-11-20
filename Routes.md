# API Routes Documentation

## Unauthenticated Routes

### `GET /api/v1/health`
**Description**: Checks if the server is running.  
**Response**:  
- **200 OK**: Server is running.

---

### `POST /api/v1/accounts/checkmail`
**Description**: Checks if an account with the provided email already exists.  
**Request Body**:
```json
{
  "email": "test1@example.com"
}
```
**Response**:
- **200 OK**: Email already exists.
- **404 Not Found**: No account exists with this email.

---

### `POST /api/v1/auth/login`
**Description**: Authenticates a user and generates a JWT token.  
**Request Body**:
```json
{
  "email": "test1@example.com",
  "password_hash": "hash123"
}
```
**Response Body**:
```json
{"token": "eyJhbGciOiJI5cCI6IkpXVCJ9.eyJzdWIiOiIxMgRG90IjoxNTE2MjM5MDIyfQ.SflKxwRJSMe6yJV_adQssw5c"}
```
**Response**:
- **200 OK**: User successfully logged in
- **404 Not Found**: User with that email doesn't exist
- **401 Unauthenticated**: Invalid email or password

---

### `POST /api/v1/auth/register`
**Description**: Registers a new user and generates a JWT token.  
**Request Body**:
```json
{
  "email": "test1@example.com",
  "password_hash": "hash123"
}
```
**Response Body**:
```json
{"token": "eyJhbGciOiJI5cCI6IkpXVCJ9.eyJzdWIiOiIxMgRG90IjoxNTE2MjM5MDIyfQ.SflKxwRJSMe6yJV_adQssw5c"}
```
**Response**:
- **200 OK**: User successfully registered
- **401 Unauthenticated*: User with this email already exists

---

## Authenticated Routes
Authentication is required to access the following routes. Please provide a valid JWT in the `Authorization` header.

### `POST /api/v1/accounts/changepwd`
**Description**: Changes the password of a user. 
**Request Body**:
```json
{
  "password_hash": "newHash123"
}
```
**Response**:
- **200 OK**: Password updated successfully.
- **401 Unauthenticated**: JWT Token is invalid.

---

### `POST /api/v1/accounts/logout`
**Description**: Logs the user out and thereby blacklists the JWT token.
**Response**:
- **200 OK**: Logout successful.
- **401 Unauthenticated**: JWT Token is invalid or already blacklisted.

---

### `POST /api/v1/accounts/delete`
**Description**: Deletes the user's account.
**Response**:
- **200 OK**: Account deleted successfully.
- **401 Unauthenticated**: JWT Token is invalid.

---

### `POST /api/v1/sync/fetch`
**Description**: Fetches the encrypted vault for the authenticated user.
**Response**:
- **200 OK**: Vault data returned successfully.
- **401 Unauthenticated**: JWT Token is invalid.

---

### `POST /api/v1/sync/update`
**Description**: Updates the user's encrypted vault. 
**Request Body**:
```json
{
  "encrypted_data": "newEncryptedDataString"
}
```
**Response**:
- **200 OK**: Vault updated successfully.
- **401 Unauthenticated**: JWT Token is invalid.

## Input Validation:
- **Email**: Must be a valid email format.
- **Password Hash**: Max length of **1024 characters**.
- **Encrypted Data**: Max length of **1048576 bytes (1 MB)**.
# Testing Configuration

In Order to catch bugs early on and to ensure the API is bug free and working as intended there are end-to-end tests implemented.

## Test Code Setup:
The test code is organized as follows:
```
.
├── src/
└── tests/
    ├── common/
    │   └── mod.rs
    ├── test_auth.rs
    ├── test_basic.rs
    ├── test_checkmail.rs
    ├── test_health.rs
    ├── test_register.rs
    └── test_token.rs
```
### Test Helper Functions

The helper functions, including the `TestServer` setup and database initialization, are defined in `mod.rs`.  
These functions are executed for each test to ensure a clean environment.

## Test Execution
To execute the tests, use the following command:
```
cargo test -- --test-threads=1
```

**Note:** Currently, it is not possible to run tests in parallel.

## Test Workflow
The current test workflow consists of the following test files:

### `test_token.rs`
- **Login** → Get JWT → Use JWT for all authenticated endpoints.
- **Login** → **Logout** (blacklist token) → Try using blacklisted token on all authenticated endpoints.
- **Login** → **Delete Account** → Try using token of deleted account on all authenticated endpoints.
- Use malformed JWT token.
- Use JWT token with invalid signature.
- Use JWT token with modified claims.
- Use expired JWT token.

### `test_basic.rs`:
- **Register** → **Login** → **Logout**.
- **Register** → **Login** → **Change Password** → Login with new password.
- **Register** → **Login** → **Delete Account** → Try to log in again.
- Register with an existing email → Should fail.
- Login with a non-existent email → Should fail.
- Login with a wrong password → Should fail.

### `test_checkmail.rs`:
- Check existing email
- Check non-existing email
- Send malformed email
- Send empty email
- Send very long email
- Send unexpected JSON structure

### `test_register.rs`:
- Register with valid credentials
- Register with invalid email format
- Register with empty password
- Register with very long password
- Register with very long email
- Register same email twice
- Register with special characters in email
- Send unexpected JSON structure

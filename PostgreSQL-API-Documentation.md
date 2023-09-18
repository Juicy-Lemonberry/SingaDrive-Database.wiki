# User Schema

User Schema will contain all tables, functions and views related to user accounts and information.

## Tables

### `accounts`

Table where each row represents a user account.

| Data Type           | Column Name    | Description       |
|--------------------|----------------|-------------------|
| int                | id             | Primary Key       |
| varchar(64)        | username       | Unique |
| varchar(64)        | display_name   | Default to `username` column                 |
| varchar             | email          | Unique |
| BYTEA              | hashed_password| Encrypted with bcrypt on NodeJS                 |
| timestamp           | created_at     | Default to current timestamp |

### `account_sessions`

Table where each row stores a session token tied to a user's account.

| Data Type           | Column Name    | Description       |
|--------------------|----------------|-------------------|
| int                | id             | Primary Key       |
| int                | account_id     | Foreign Key (References `accounts`) |
| varchar            | session_token  | Unique |
| text               | browser_info   |                  |
| timestamp          | expiry_time    | Defaults to 30 days after row insertion |
| timestamp          | created_at     | Defaults to current timestamp |
| timestamp          | last_used      | Defaults to current timestamp |

## Functions

### `check_user_availability`

| Parameter Index | Parameter Name | Parameter Type | Description |
| ----------------|----------------|----------------|-------------|
| 1 | username | TEXT | |
| 2 | email | TEXT | |

Use this function to check if a username or email is already taken in the database.

> Useful for registration

**Returns**: A message based on the availability of the username/email:

* `USERNAME`, if the username is taken.
* `EMAIL`, if the email is already in use.
* `OK`, when the username and email is not taken.

### `create_account_session`

| Parameter Index | Parameter Name | Parameter Type | Description |
| ----------------|----------------|----------------|-------------|
| 1 | account_id | id | |
| 2 | browser_info | TEXT | Information of the user's current browser |

Use this function to create a new account session token, useful for persistent login.

> See [Issue #4](https://github.com/Juicy-Lemonberry/SingaDrive-Database/issues/4), current uses username...

**Returns**: The session token itself.<br>
**Throws Exception** when the coressponding account doesn't exist.
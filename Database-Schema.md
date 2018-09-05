# users
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| email/username  | string  | not null, indexed, unique |
| password_digest | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

index on username, unique: true
index on session_token, unique: true

# companies
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| Content Cell  | Content Cell  | Content Cell  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

# transactions
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

# watchlist memberships
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| Content Cell  | Content Cell  | Content Cell  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

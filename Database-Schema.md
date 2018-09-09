# users
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| email  | string  | not null, indexed, unique |
| password_digest | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first name  | string  | not null |
| last name  | string  | not null |
| street address  | string  | not null |
| city  | string  | not null |
| state  | string  | not null |
| zip  | int  | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on username, unique: true
* index on session_token, unique: true

# companies
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| name  | string  | not null  |
| symbol  | string  | not null  |
| info  | string  | not null |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* info will end up being multiple fields, but I am unsure what will be dynamically pulled from an API (52 weeks high, PE ratio, etc.) and what I will store

# portfolio
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| user_id  | int  | not null, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |


# transactions
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| user_id  | int  | not null, indexed, foreign key  |
| portfolio_id  | int  | not null, indexed, foreign key  |
| transaction_type  | string  | not null,[buy,sell,deposit,withdraw]  |
| company_id  | int  | foreign key  |
| shares  | int  |   |
| price  | decimal  |   |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on user_id


# watchlist memberships
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| user_id  | int  | not null, indexed, foreign key  |
| company_id  | int  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on user_id
* index on company_id
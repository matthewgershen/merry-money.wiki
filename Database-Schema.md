# users
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| email  | string  | not null, indexed, unique |
| password_digest | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first_name  | string  | not null |
| last_name  | string  | not null |
| street_address  | string  |  |
| city  | string  |  |
| state  | string  |  |
| zip  | int  |  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on email, unique: true
* index on session_token, unique: true

# companies
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| symbol  | string  | not null, indexed, unique  |
| name  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on symbol, unique: true
* index on name, unique: true

# portfolio_snapshots
***
| column name   | data type | details  |
| ------------- | ------------- | ------------- |
| id | int  | not null, primary key |
| user_id  | int  | not null, foreign key  |
| cash  | decimal  | not null  |
| assets  | decimal  | not null  |
| total_value  | decimal  | not null  |
| date  | date  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on user_id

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
* index on company_id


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
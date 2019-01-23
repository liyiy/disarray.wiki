## Users
|column name| data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |     
| username  |string   |not null, indexed   | 
|email|string|not null|       
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
* index on username, unique: true
* index on session_token, unique: true 

## Servers 
|column name| data type | details |
|---|---|---|
|id | integer | not null, primary key |
|name | string | not null |
| owner id | string | not null |

## Channels
|column name| data type | details |
|---|---|---|
|id | integer | not null, primary key |
|name | string | not null |
| server id | string | not null, foreign key |

## Messages
|column name| data type | details |
|---|---|---|
|id | integer | not null, primary key |
|name | string | not null |
| server id | string | not null, foreign key |


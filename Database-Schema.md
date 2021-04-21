-----------------------------------------------------------

# Users
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| user_name      | varchar(45)   | not null              |
| email          | email(100)    | not null, unique      |
| hased_password | varbinary(255)| not null              |




-----------------------------------------------------------



# Posts
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| caption        | varchar(100)  |                       |
| url            | varchar       | not null              |
|userId          |int            | not null, FK          |
|createdAt       |datetime       | not null              |
|updatedAt       |datetime       | not null              |
-----------------------------------------------------------


# Likes
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| userId         |int            |not null, FK               |
| postId         | int           |not null, FK               |
|                |               |                       |

-----------------------------------------------------------


# Comments
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| userId         | int           | not null, FK              |
| postId         | int           | not null, FK              |
| body           |varchar(100)   | not null              |
|createdAt       |datetime       | not null              |
|updatedAt       |datetime       | not null              |

-----------------------------------------------------------
# Following 
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
|followerId      |int            |not null, FK           |
|followeeId      |int            |not null, FK           |
|                |               |                       |

-----------------------------------------------------------
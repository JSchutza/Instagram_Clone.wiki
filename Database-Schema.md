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
|                |               |                       |
|                |               |                       |


-----------------------------------------------------------


# Likes
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
|                |               |                       |
|                |               |                       |
|                |               |                       |

-----------------------------------------------------------


# Comments
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| creator_id     | int           | not null              |
| post_id        | int           | not null              |


-----------------------------------------------------------
# Following 
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
|                |               |                       |
|                |               |                       |
|                |               |                       |

-----------------------------------------------------------
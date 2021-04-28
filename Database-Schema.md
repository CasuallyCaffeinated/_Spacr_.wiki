## Welcome to the *Spacr* Database Schema Page

#### The database was made using *PostgresQL* and *Sequelize*.

#### The image of the database schema can be found here: [Spacr Schema](https://dbdiagram.io/d/6085fd51b29a09603d1210a0).
***
## ```Users``` 
| column_name     | data_type | details                     |
|-----------------|-----------|-----------------------------|
| id              | int       | primary key, auto-increment |
| first_name      | string    | not null                    |
| last_name       | string    | not null                    |
| username        | string    | not null, unique, indexed   |
| email           | string    | not null, unique, indexed   |
| hashed_password | string    | not null                    |
| created_at      | datetime  | not null                    |
| updated_at      | datetime  | not null                    |
* Username is indexed
* Email is indexed
* ```Users``` has a ```hasMany``` Sequelize association with ```Comments```. One user ```hasMany``` comments.  
* ```Users``` has a ```hasMany``` Sequelize association with ```Photos```. One user ```hasMany``` photos. 
***
## ```Photos```
| column_name | data_type | details                     |
|-------------|-----------|-----------------------------|
| id          | int       | primary key, auto-increment |
| title       | string    | not null                    |
| category    | string    | not null                    |
| description | string    |                             |
| photoUrl    | string    | not null                    |
| authorCredited| string    | not null                    |
| user_id     | int       | foreign key, auto-increment |
| created_at  | datetime  | not null                    |
| updated_at  | datetime  | not null                    |
* ```Photos``` has a ```belongsTo``` Sequelize association with ```Users```. Many photos belong to a user.  
* ```user_id``` is the foreign key that points to the ```Users``` table. 
* ```Photos``` has a Sequelize association with the join table ```Photos_Albums```.
***
## ```Photos_Albums```
| column_name | data_type | details                               |
|-------------|-----------|---------------------------------------|
| id          | int       | primary key, auto-increment           |
| photos_id   | int       | not null, auto-increment, foreign key |
| albums_id   | int       | not null, auto-increment, foreign key |
* ```Photos_Albums``` is a Sequelize join table.
* It has two foreign keys within it. One key points towards the ```Photos``` table and the other key points towards the ```Albums```. 
***
## ```Albums```
| column_name | data_type | details                     |
|-------------|-----------|-----------------------------|
| id          | int       | primary key, auto-increment |
| title       | string    | not null, max 40 characters |
| created_at  | datetime  | not null                    |
| updated_at  | datetime  | not null                    |
* ```Albums``` has a Sequelize association with the join table ```Photos_Albums```.
***
## ```Comments```
| column_name | data_type | details                       |
|-------------|-----------|-------------------------------|
| id          | int       | primary key, auto-increment   |
| body        | string    | not null, max 200 characters  |
| photo_id    | int       | foreign key, auto-increment   |
| user_id     | int       | foreign key, auto-increment   |
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |
* ```Comments``` has a ```belongsTo``` Sequelize association with ```Users```. Many comments belong to a user. 
* ```Comments``` has a ```belongsTo``` Sequelize association with ```Photos```. Many comments belong to a photo. 
***


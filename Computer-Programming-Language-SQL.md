### 16. SQL 

  &emsp; Limited in one server, so NoSQL will be   
  &emsp; SQL will stay for while  
  &emsp; Good database index will speed processing time  
       
MySQL (mysql)  

Error  

  <ul> 

   Acces denined [6]   
       You need to log into mysql and add new user with password  
       after this you need to log in with the user ID like  
       `$ mysql -u <user ID>`  
       or  
       `$ sudo mysql -u root -p`  
  
  </ul> 

Import database         
    `$ mysql -u <user ID>`          
    ```
    mysql> SHOW DATABASES;      
        if your database not existed      
    mysql> CREATE DATABASE <database name>;     
    mysql> exit;      
    $ mysql -u <user ID> -p <database name> < <SQL file> [7]     
    ```

Create table using Shell:   
    
  <ul> 

  CREATE DATABASE movies;    
  USE movies;    
  CREATE TABLE movies(title VARCHAR(50) NOT NULL,genre VARCHAR(30) NOT NULL,director VARCHAR(60) NOT NULL,release_year INT NOT NULL,PRIMARY KEY(title));    
  INSERT INTO movie (title, releae_year, genre, director) VALUES ('The Fisher King', '1991', 'drama', 'Terry Gilliam');    
  SELECT * FROM movie;    

  </ul> 

See column:  
   
  <ul>  

  SELECT \<database>;    
  DESCRIBE \<table name>;      

  </ul> 

Conditional search  

  ```
  SELECT * FROM Posts WHERE AnswerCount >= 3 AND PostTypeId = 1

  Table: Products

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| low_fats    | enum    |
| recyclable  | enum    |
+-------------+---------+

SELECT product_id
  FROM Products
    WHERE low_fats = 'Y' 
    AND
    recyclable = 'Y'

  ```

Sort

  <ul> 

  SELECT statement... [WHERE condition | GROUP BY `field_name(s)` HAVING condition] ORDER BY `field_name(s)` [ASC | DESC]     
  ```
  SELECT * 
    From Users 
      WHERE DisplayName = ‘Cloud’ 
      OREDER BY Reputation DESC    
  ``` 
  from Data Explorer in StackExchange 
 
  </ul>   

Inside    
Information is in mysql database, so don’t remove it

  <ul> 
  
  ```
  SELECT User, Host, Password 
    FROM mysql.user;
  ```
  
  </ul> 

#### 16.1. Function
  <ul>
  Aggregate  
  COUNT

  </ul> 

#### 16.2. Operator
  <ul> 
  
  The IS NULL Operator   
  The IS NULL operator is used to test for empty values (NULL values).   

  The following SQL lists all customers with a NULL value in the "Address" field:  
  ```
  SELECT CustomerName, ContactName, Address   
    FROM Customers   
      WHERE Address IS NULL;  
  ```
  HAVING      
  HAVING operates on aggregates. Since COUNT is an aggregate function, you can't use it in a WHERE clause.

  </ul>

### 17. PostgreSQL
       
`sudo bash logged in root user`  
`su -c “psql” – postgres` enter postgres  
`\l` see all database and to exit press q key  
`SELECT datname FROM pg_database;` see all database  
`\c [database_name]` enter to see specific database  
`\dt` see table in database  
`exit` to exit the PostgreSQL   

       
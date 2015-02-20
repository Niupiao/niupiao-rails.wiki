# Database Setup
Okay, so here's what I did:
```yml
development:
  adapter: mysql2
  database: niu
  encoding: utf8
  username: niu
  password: 
```
* Enter the MySql prompt as root: `mysql -u root -p` (it asks for a password, I never set one, so just press enter)  
* Create your local WSO database: `CREATE DATABASE niu;`  
* Create a user/pass for the DB: `CREATE USER 'kevin'@'localhost' IDENTIFIED BY 'my_password';`  
* Grant yourself access to DB: `GRANT ALL ON niu.* TO 'kevin'@'localhost';`  
* Run `mysql.server start`  
* Run `rails server`
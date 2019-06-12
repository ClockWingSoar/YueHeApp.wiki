### How to setup mysql
[detail guide see here](http://www.ntu.edu.sg/home/ehchua/programming/sql/mysql_howto.html) 

Account

    root/5688Sove  localhost:3306  
    soveran/5688Sove  //operator  
Steps to connect to mysql db:

    1. cd C:\mysql\bin  
    2. mysqld --console
    3. open a new cmd to the same location
    4. mysql -u soveran -p  
    5. enter password 5688Sove
    
Common operations:

    1. mysql> use yuehe; //change to use schema "yuehe"
       Database changed
    2. mysql> show databases;
        +--------------------+
        | Database           |
        +--------------------+
        | information_schema |
        | mysql              |
        | performance_schema |
        | sys                |
        | yuehe              |
        +--------------------+
        
    3. mysql> show schemas; //looks like it's the same with database.
        +--------------------+
        | Database           |
        +--------------------+
        | information_schema |
        | mysql              |
        | performance_schema |
        | sys                |
        | yuehe              |
        | yuehedb            |
        +--------------------+
        
    4. mysql> create database if not exists yuehedb;//to create a database.
       Query OK, 1 row affected (0.02 sec)
       
    5. mysql> use yuehedb; // to change to use the newly created db.
        Database changed
        
    6. mysql> drop table if exists client;
        Query OK, 0 rows affected, 1 warning (0.01 sec)
        
    7. mysql> create table client (id varchar(5), shop_id varchar(5), name varchar(20), age int, gender varchar(10), symptom varchar(100));
    Query OK, 0 rows affected (0.09 sec)
    
    8. CREATE TABLE `yuehedb`.`cosmeticshop` (
      `id` VARCHAR(5) NOT NULL,
      `name` VARCHAR(20) NOT NULL,
      `owner` VARCHAR(45) NOT NULL,
      `contact_method` VARCHAR(11) NULL,
      `location` VARCHAR(10) NULL,
      `size` INT NULL,
      `discount` FLOAT NULL,
      `description` VARCHAR(100) NULL,
      PRIMARY KEY (`id`),
      UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE)
    COMMENT = '美容院表';







Steps to setup mysql db:

    // Change directory to the MySQL's binary directory
    // Suppose that your MySQL is installed in "c:\myWebProject\mysql"
    c:
    cd \myWebProject\mysql\bin
     
    // Initialize the database. Create a root user with random password. Show the messages on console
    mysqld --initialize --console
    ......
    ...... [Note] A temporary password is generated for root@localhost: xxxxxxxx
    
    C:\Users\YIXIANGZhong>cd C:\mysql

    C:\mysql>cd bin
    
    C:\mysql\bin>mysqld  --initialize --console
    2019-06-12T10:34:38.574807Z 0 [System] [MY-013169] [Server] C:\mysql\bin\mysqld.exe (mysqld 8.0.16) initializing of server in progress as process 17908
    2019-06-12T10:34:45.809423Z 5 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: jd/ag3/Sy-ud
    2019-06-12T10:34:50.774686Z 0 [System] [MY-013170] [Server] C:\mysql\bin\mysqld.exe (mysqld 8.0.16) initializing of server has completed
    
    C:\mysql\bin>
    
    C:\WINDOWS\system32>cd C:\mysql\bin

    C:\mysql\bin>mysql -u root -p
    Enter password: ************
    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 14
    Server version: 8.0.16
    
    Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
    
    Oracle is a registered trademark of Oracle Corporation and/or its
    affiliates. Other names may be trademarks of their respective
    owners.
    
    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
    
    mysql> alter user 'root'@'localhost' identified by '5688Sove';
    Query OK, 0 rows affected (0.01 sec)
    
    mysql> create user 'soveran'@'localhost' identified by '5688Sove';
    Query OK, 0 rows affected (0.01 sec)
    
    mysql> grant all on *.* to  'soveran'@'localhost';
    Query OK, 0 rows affected (0.01 sec)

    
    
    

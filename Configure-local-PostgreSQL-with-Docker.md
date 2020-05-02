In this page, you'll learn how to launch a basic PostgreSQL instance and use it with 2D-MMORPG.  

## 1/ Configure PostgreSQL

We are going to use [this image](https://hub.docker.com/_/postgres).   
In this example, we will keep the default database *postgres* and the default user *postgres*.

Pull the image:
- _docker pull postgres_

Launch a basic PostgreSQL instance:
- _docker run --name some-postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres_

Go to the PostgreSQL CLI:
- _docker exec -it some-postgres psql -U postgres_

Then you can perform SQL sequences in order to create databases, users, tables etc.

## 2/ Configure the database  
If you need to load a PostgreSQL dump into your Docker PostgreSQL instance:
- _docker exec -i some-postgres psql -U postgres -d postgres < yourdbexport.sql_

You can then fill your .env file as such:  
`DB_NAME=postgres`  
`DB_PASS=mysecretpassword`  
`DB_USER=postgres`  
`DB_HOST=localhost`  
`DB_PORT=5432`  

You don't need to create any specific tables for 2D-MMORPG as the server will automatically create them into the database when it's launched.
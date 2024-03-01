## Docker repositories
- csharpdbimage - public repository
- csharptwitimage - private repository

We use "aswr" account, ask Anne Sofie or Ellie for password.

## Setting up the database
- Created a volume to our droplet
- Changed the path for our database file to "app/Databses/datases" and the schema.sql to "app/Databses"
- We decided to keep the sqlite, and moved it to the volume, because this was a simple way for us to detach our database from our application. 
- installed sqlite: use `sudo apt-get install -y sqlite3 libsqlite3-dev` (this has to be added to vagrant file intialiser)
- To enter sqlite use: 
> - `sqlite3 -column -header`
> - `.open "/mnt/database/minitwit.db"`
> - From there one, you can inspect the database. Remember this is direct access, meaning that you can change the database. (we need to make the database readable and make sure it's not modified this way)
> - To exit sqlite, use: "ctlr + d" as it is a "clean exit" in sqlite3 leaving no running process

![image](https://github.com/ebrvc/DevOps-GroupC/assets/89137171/5b3565e8-a808-4081-8b4f-56f82d8873f7)

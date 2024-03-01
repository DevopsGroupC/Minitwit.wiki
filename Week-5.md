## Docker repositories
- csharpdbimage - public repository
- csharptwitimage - private repository

We use "aswr" account, ask Anne Sofie or Ellie for password.

## Setting up the database
- Created a volume to our droplet
- Changed the path for our database file to "app/Databses/datases" and the schema.sql to "app/Databses"
- We decided to keep the sqlite, and moved it to the volume, because this was a simple way for us to detach our database from our application. 
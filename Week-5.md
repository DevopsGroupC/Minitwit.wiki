## Docker repositories
- csharpdbimage - public repository
- csharptwitimage - private repository

We use "aswr" account, ask Anne Sofie or Ellie for password.

## Setting up the database
- Created a volume to our droplet
- Changed the path for our database file to "app/Databases/databases" and the schema.sql to "app/Databases"
- We decided to keep the sqlite, and moved it to the volume, because this was a simple way for us to detach our database from our application. 
- installed sqlite: use `sudo apt-get install -y sqlite3 libsqlite3-dev` (this has to be added to vagrant file intialiser)
- To enter sqlite use: 
> - `sqlite3 -column -header`
> - `.open "/mnt/database/minitwit.db"`
> - From there one, you can inspect the database. Remember this is direct access, meaning that you can change the database. (we need to make the database readable and make sure it's not modified this way)
> - To exit sqlite, use: "ctlr + d" as it is a "clean exit" in sqlite3 leaving no running process

![image](https://github.com/ebrvc/DevOps-GroupC/assets/89137171/5b3565e8-a808-4081-8b4f-56f82d8873f7)

## Setting up the pre-production server
To set up a pre-production server that works with our development branch we copied the method of setting up the production server.
Therefore we created new files that were copies of the files used for the production server. Below we will mention the files, and any important changes to them.

### preproduction_vagrantfile
We made new keys to use for the pre-production server, and used these instead. We also made sure to use the `remote_files_preproduction` (see changes to the files in here below). 

### preproduction-deployment.yml
First of all we changed it such that the workflow is activated on a push to develop. Then we made sure that we use the `Dockerfile-pre` (see changes to this file below). We made sure that we used the preproduction key when deploying to the server. 

### Folder: remote_files_preproduction with deploy.sh and docker-compose.yml in it
The `docker-compose.yml` is almost similar to the file used for the production server, however we do not link it with the volume that the production server is using for the database. And it is making use of the repository called `csharptwit-preproduction`. The `deploy.sh` is the same as the production server's file. 

### Dockerfile-pre
Because we have an appsettings.json file for both development and production, we made sure that the Dockerfile-pre was linking to the development appsetting file. 

## Switching to ORM
- Because we already work with a lot of Microsoft's services, we decided on using `Entity Framework Core` which is an ORM made by Microsoft. 

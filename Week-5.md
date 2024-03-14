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

## Complete deployment flow overview 🚧👷‍♀️Under construction👷🚧
### GitHub Actions Workflow (production.yml and preproduction.yml): 

This is the entry point of the deployment process. It's triggered on pull requests or manual dispatches against the ```main``` branch for ```production``` and ```develop``` for ```preproduction```. 

> [!IMPORTANT]
> Triggering a workflow in Github Actions creates a virtual machine in which all next steps are executed. 

The workflow consists of several jobs:
- Checkout: Checks out the source code.
- Docker Login: Logs into Docker Hub using secrets stored in the GitHub repository.
- Docker Build and Push: Builds the Docker image of your application and pushes it to Docker Hub, tagging it as the latest version.
- SSH Configuration and Deployment: Configures SSH using the provided keys and credentials, and runs the deploy.sh script described next.

### deploy.sh: 
This shell script is first called by the deployment workflow and runs inside the Github Actions virtual machine. It uses the installed Docker engine (installed by the production.yml workflow when the ```Set up Docker Buildx```step was executed) to pull the latest image of the csharp-minitwit app (pushed by the ```Build and push csharptwitimage```step from the production.yml workflow) from Docker Hub and starts or updates the app container according to the docker-compose.yml file.

### docker-compose.yml: 
It spins up a container using the latest Docker image of the csharp-minitwit pulled from our Docker Hub repository and sets up the necessary ports and volumes.

### vagrantfile: 
> [!IMPORTANT]
> I am missing to understand the provisioning of the vagrantfile to the Digital Ocean droplet. Is this manually made? If so, it looks to me that the deployment workflow dies after running the docker-compose file, but that csharp-minitwit container actually dies in the Github Actions virtual machine, and it is not that container which is used inside the droplet. [To confirm with Cecilia and team]

This is used for provisioning and managing the virtual machine on Digital Ocean. It:

- Sets up a Digital Ocean droplet as per the configuration.
- Installs Docker and Docker Compose on the droplet.
- Opens necessary ports (for your app and SSH).
- Sets environment variables needed by your app and the deploy.sh script.

It seems the Vagrantfile is primarily used for setting up the environment on Digital Ocean, ensuring the droplet is correctly configured to run your application. The deploy.sh script is then responsible for the actual deployment of your application using Docker Compose.

### create_droplet.rb
> [!IMPORTANT]
> I am missing to understand when and if this file is called somewhere in the deployment flow.

## Switching to ORM
- Because we already work with a lot of Microsoft's services, we decided on using `Entity Framework Core` which is an ORM made by Microsoft. 

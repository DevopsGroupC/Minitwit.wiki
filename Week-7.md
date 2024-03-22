### Setting up monitoring
To set up monitoring we changed our docker compose files to include grafana and prometheus. Furthermore we made the file `prometheus.yml`. Because our workflow is not pushing any changes to the `docker-compose.yml` file onto our server, we shh into the server and changed the `docker-compose.yml` file to the new one, and we made a secure copy of our `prometheus.yml` file onto the server by using this command `scp prometheus.yml root@209.38.178.164:/csharp-minitwit/prometheus.yml`. 
After making sure that the correct files was on our server we ran `docker compose -f docker-compose.yml pull
docker compose -f docker-compose.yml up -d` to take down the old docker image and create the new one that included the grafana and prometheus. After setting up the grafane and prometheus, we changed the password to what Helge asked us to do. 


### Releases
we are using semantic-release plugin together with the "release" workflow file. semantic-release is originally meant for publishing and working with node/npm packages, but we are using it purely for the functionality of automating and publishing github releases.
Check the following link for more examples: [LINK](https://semantic-release.gitbook.io/semantic-release/recipes/release-workflow/maintenance-releases)

#### making fixes:
* feat: initial commit # => v1.0.0 on @latest
* fix: a fix # => v1.0.1 on @latest

#### adding features:
* feat: initial commit # => v1.0.0 on @latest
* fix: a fix # => v1.0.1 on @latest
* feat: adding a small feature # => v1.1.0 on @latest

#### Releasing a breaking change
* feat: initial commit # => v1.0.0 on @latest
* feat: drop Node.js 6 support \n\n BREAKING CHANGE: Node.js >= 8 required # => v2.0.0 on @latest


By default semantic-release uses the Angular Commit Message Conventions and triggers releases based on the following rules:
https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines
* feat: A new feature
* fix: A bug fix
* docs: Documentation only changes
* style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* refactor: A code change that neither fixes a bug nor adds a feature
* perf: A code change that improves performance
* test: Adding missing or correcting existing tests
* chore: Changes to the build process or auxiliary tools and libraries such as documentation generation

#### Copying files from local to remote server
To make sure that the files we have placed on the server is dynamically updated, we added to the workflow that the files should be secured copied (`scp`) into the server every time the workflow runs. Therefore, if we change something in the files (in the `remote_files` and `remote_files_preproduction` folders) locally it will be automatically deployed to the server when the workflow runs. 














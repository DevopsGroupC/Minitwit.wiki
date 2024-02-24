## CI/CD workflow
Considerations:
- we need to set up tests in our github actions
- modify github actions to create docker images and run in a vm? (needs more digging)
- delete the previous container
- set up the public ssh keys
- deploy a droplet(vm)in digital ocean
- we will user vagrant-digital ocean provider (can we use terraform?: Answer: we will be introduced to Terraform later in the course)

From [Session 3](https://github.com/itu-devops/lecture_notes/blob/master/sessions/session_03/Slides.md#f-automatic-provision-of-remote-virtual-machines-at-digitalocean-via-a-web-api-2) there are some waya for automating the creation of virtual servers:
- Automatic provision of remote virtual machines at DigitalOcean via a web-API 
- Automatic provision of remote clusters of virtual machines at DigitalOcean via Vagrant

DockerHub- alternative way to store docker images.
-for the free plan, repositories should be public.
- make an account on dockerhub, and set your username and password. 

Interesting error from the exercises:
![image](https://github.com/ebrvc/DevOps-GroupC/assets/89137171/ccd6ee33-9e46-40cf-8ab3-33d636959727)

the command inside vagrant file is not recognise, therefore the docker plugins do not end up being installed in the VM. **Solution:** entered via openSSH and manually installed docker-compose-v2 and docker.service

it solved the github action issue
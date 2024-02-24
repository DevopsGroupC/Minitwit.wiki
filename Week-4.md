## CI/CD workflow
- we need to set up tests in our github actions
- modify github actions to create docker images and run in a vm? (needs more digging)
- delete the previous container
- set up the public ssh keys
- deploy a droplet(vm)in digital ocean
- we will user vagrant-digital ocean provider (can we use terraform?)

from [Session 3](https://github.com/itu-devops/lecture_notes/blob/master/sessions/session_03/Slides.md#f-automatic-provision-of-remote-virtual-machines-at-digitalocean-via-a-web-api-2) there are some wait for automating the creation of virtual servers:
- Automatic provision of remote virtual machines at DigitalOcean via a web-API 
- Automatic provision of remote clusters of virtual machines at DigitalOcean via Vagrant
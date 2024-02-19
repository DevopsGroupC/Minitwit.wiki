# Updates
## Deployment
- We introduced a deployment script through the use of ```Github Actions```. This tool allows us to define workflows that will run automatically under specific events.
- Every push to the ```main``` branch (which represents a new release to production) will trigger the ```Docker Image CI``` workflow that deploys our application to Digital Ocean. 
- This integration is facilitated by the previously implemented ```Dockerfile```, which builds an image of our application to be uploaded to the host provider.

## Refactoring
- Changed the models layout (added capital letters where needed).
- Removed ```Index.cshtml``` and ```PublicTimeline.cshtml```, no longer needed.
- We tested removing the Shared folder and we found out we need it to keep the app's functionality.
- Added a MessageHelper method in Utils and slightly refactored code where that functionality was used and refactored the /register endpoint by merging both GET and POST methods.
- App behaviour, error and display messages were refactored to fix broken tests.
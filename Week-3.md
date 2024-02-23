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

## API
To align our platform with the ITU-MiniTwit Simulator API specifications, we will need to ensure your application can handle the same endpoints, HTTP requests, and status codes as outlined in the provided Python Flask simulator code. 
endpoints we need to fix:

### /`register`
- Method: `POST`
- Functionality: Registers a new user with username, email, and password.
- changes: Respond with HTTP 204 No Content on success or 400 Bad Request with an error message if there are validation issues.

### /`msgs` and `/msgs/<username>`
- Method: `GET` (and `POST` for /msgs/<username>)
- Functionality: Fetches messages globally or for a specific user. Allows posting a new message as a specific user.
- Changes: Implement endpoints to fetch messages, ensuring you filter out flagged messages and limit the number of messages returned. For posting messages as a specific user, ensure the user is authenticated and authorized to post the message

### `/fllws/<username>`
- Method: `GET` and `POST`
- Functionality: Fetches the list of users a specific user follows or updates the follow/unfollow status.
- changes:  Create actions to manage following and unfollowing users. For the GET request, return a list of usernames the given user is following. For the POST request, update the follower relationship based on the JSON payload indicating whether to follow or unfollow a user.

### `/latest`
Method: `GET`
Functionality: Returns the latest processed simulator action ID.
Changes: Store the latest processed command ID in a file. Implement an endpoint to read and return this value.

we made a separate controller named `APIController.cs` with rhe [[ApiController]](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.apicontrollerattribute) attribute and [[Route]](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.routeattribute) attribute. Route attribute is set to api, which will become a new directory for all the actionTasks inside our API controller




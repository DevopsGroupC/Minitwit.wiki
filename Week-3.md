# Updates
## Refactoring
- Changed the models layout (added capital letters where needed).
- Removed Index.cshtml and PublicTimeline.cshtml, no longer needed.
- We tested removing the Shared folder and we found out we need it to keep the app's functionality.
- Added a MessageHelper method in Utils and slightly refactored code where that functionality was used and refactored the /register endpoint by merging both GET and POST methods.
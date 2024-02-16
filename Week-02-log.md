# Main considerations:
## wokflow
- we will be using gitflow branching model: https://nvie.com/posts/a-successful-git-branching-model/. It is recommended to use git rebase instead of git merge into your own branch.

## Programming language
- We will use ASP.NET Core MVC as "`ASP.NET Core is a cross-platform, high-performance, open-source framework for building modern, cloud-enabled, Internet-connected apps"`. Part of the .NET ecosystem, primarily using C#, a statically typed language known for its robustness and versatility. C# is also strongly typed making our program safe.
- We are using Model-View-Controller (MVC) pattern. The Model represents the data and business logic, the View is the user interface, and the Controller handles the input, converting it to commands for the Model or View.
- Razor Pages(https://learn.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-8.0) is a page-based programming model that makes building web UI easier and more productive.
- NET 8.0 is the latest long-term supported release

Used tools:
- git krakken
- postman
- swagger api documentation for our api so we can test it better

## Database
- Database service using Dabber(ORM) and sqLite (it was a requirement, since we took the same as the python programming language used). Dabber is chosen because {}
- Dependency injection is implemented so we can easily change the database service.

## 


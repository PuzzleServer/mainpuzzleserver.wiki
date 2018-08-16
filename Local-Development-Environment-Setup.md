# Things to install with/in Visual Studio:
* Visual Studio 2017 most recent version
* ASP.Net and Web Development (workflow on installer page)
* .NetCore 2.1 SDK (currently needs to be downloaded separately) Microsoft.com/net/download
* (Might need Azure SDK later, not currently required)

For more details instructions, please see: [Installing EF Core](https://docs.microsoft.com/en-us/ef/core/get-started/install/)

Set up guide for deploying the database for the first time:
https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/new-db

Open the Package Manager Console and run Update-Database

Special instructions for this project - when running "Update-Database" you may need to change the default project to "Data"
You can find the connection string in ServerCore/appsettings.json if you don't want to use the default database installed by VS17.
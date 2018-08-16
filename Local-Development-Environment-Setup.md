# Things to install with/in Visual Studio:
* Visual Studio 2017 most recent version
  * During the visual studio install process, make sure you have the following workflow(s)
  * ASP.Net and Web Development (under **Web & Cloud**)
  * Optional: Install Azure SDK (not currently required)
* [.NetCore 2.1 SDK](https://www.microsoft.com/net/download/core)  
  * Needs to be downloaded separately  

For more details instructions, please see: [Installing EF Core](https://docs.microsoft.com/en-us/ef/core/get-started/install/)

Open the Package Manager Console and run Update-Database

 (Ignore for right now) Special instructions for this project - when running "Update-Database" you may need to change the default project to "Data" You can find the connection string in ServerCore/appsettings.json if you don't want to use the default database installed by VS17.

For more detailed instructions: Set up guide for deploying the database for the first time: https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/new-db
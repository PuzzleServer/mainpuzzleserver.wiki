Make sure you're using the Visual Studio 2017 most recent version.  During the Visual Studio install process, make sure you have the following workflow(s):
  * ASP.Net and Web Development (under **Web & Cloud**)
  * Optional: Install Azure SDK (not currently required, but needed for file uploads)

Install [.NetCore 2.1 SDK](https://www.microsoft.com/net/download/core).  Note that this needs to be downloaded separately from Visual Studio.  Also, note that the link at the beginning of this paragraph takes you to the latest version, which is not 2.1.  So you have to find 2.1 manually.

Next, install EF Core by doing the following.  (For more detailed instructions, please see: [Installing EF Core](https://docs.microsoft.com/en-us/ef/core/get-started/install/)
* Open Visual Studio
* Open the package manager console with Tools->NuGet Package Manager->Package Manager Console
* Enter the command "Install-Package Microsoft.EntityFrameworkCore.SqlServer"
* Enter the command "Install-Package Microsoft.EntityFrameworkCore.Tools"

Next, open the Package Manager Console and run Update-Database.  (If Update-Database fails, look directly above the command line in Package Manager Console; you may need to change the default project to "Data".)

Advanced: You can find the connection string in ServerCore/appsettings.json if you don't want to use the default database installed by VS17.

Next, set up external authentication using the instructions at the
[External Authentication Setup wiki page](https://github.com/PuzzleServer/mainpuzzleserver/wiki/External-Authentication-Setup)

For more detailed instructions: Set up guide for deploying the database for the first time: https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/new-db

If you will be working with file uploads, ensure the Azure Storage Emulator is started. This can be launched by running "Microsoft Azure Storage Emulator" from the start menu.

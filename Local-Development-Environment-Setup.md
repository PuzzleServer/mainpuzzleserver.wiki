If you don't have Visual Studio 2022 installed, install it, making sure to include the following items during the install process:
  * ASP.Net and Web Development (under **Web & Cloud**)
  * Optional: Install Azure SDK (not currently required, but needed for file uploads)

If you already have Visual Studio installed, upgrade it to the latest version by running the Visual Studio Installer.  Then, use that installer to "Modify" Visual Studio to make sure it includes the items above.

Install [.NetCore 5.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/5.0).  Note that this needs to be downloaded separately from Visual Studio.
(NOT UNTIL WE UPDATE TO .NET 7.0) Install [.NetCore 7.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0).  Note that this needs to be downloaded separately from Visual Studio.

Next, install EF Core by doing the following.  (For more detailed instructions, please see: [Installing EF Core](https://learn.microsoft.com/en-us/ef/core/get-started/overview/install).)  
* Open Visual Studio->Open a project or solution and navigate to PuzzleServer.sln in your local repo
* Open the Package Manager Console in Visual Studio with Tools->NuGet Package Manager->Package Manager Console.
* In the Package Manager Console, run Install-Package Microsoft.EntityFrameworkCore.SqlServer
  * (This may fail with Install-Package: Project 'Default' is not found. If so, change the "Default project:" dropdown in the console to "Data". If this is blank, restart Visual Studio, ensuring you are opening the right solution)
  * (The current Version is 5.0.2; you can specify all this with Install-Package Microsoft.EntityFrameworkCore.SqlServer -Project Data -Version 5.0.2)
* In the Package Manager Console, run Update-Database.  
  * (Advanced: You can find the connection string in ServerCore/appsettings.json if you don't want to use the default database installed by VS.)

Next, set up external authentication using the instructions at the
[External Authentication Setup wiki page](https://github.com/PuzzleServer/mainpuzzleserver/wiki/External-Authentication-Setup)

For more detailed instructions: Set up guide for deploying the database for the first time: https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/new-db

If you will be working with file uploads, ensure the Azure Storage Emulator is started. This can be launched by running "Microsoft Azure Storage Emulator" from the start menu.

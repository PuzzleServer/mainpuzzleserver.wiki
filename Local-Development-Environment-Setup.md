If you don't have Visual Studio 2017 installed, install it, making sure to include the following items during the install process:
  * ASP.Net and Web Development (under **Web & Cloud**)
  * Optional: Install Azure SDK (not currently required, but needed for file uploads)

If you already have Visual Studio installed, upgrade it to the latest version by running the Visual Studio Installer.  Then, use that installer to "Modify" Visual Studio to make sure it includes the items above.

Install [.NetCore 2.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.1).  Note that this needs to be downloaded separately from Visual Studio.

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

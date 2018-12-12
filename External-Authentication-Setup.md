Right click on the ServerCore project and pick "Manage User Secrets" (this creates a file with the correct guid for the project).
Add the values sent out in the email (or talk to someone who is already set up) for the client id & password.

If you added the values before the policy changes were merged in on 12/12/18 make the following changes to the secrets in the json:

Authentication:Microsoft:ApplicationId >>>>>> Authentication-Microsoft-ApplicationId

Authentication:Microsoft:Password >>>>>> Authentication-Microsoft-Password

More details:
https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-2.1&tabs=windows#secret-manager
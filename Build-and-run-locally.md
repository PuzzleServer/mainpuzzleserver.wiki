# Overview
This page assumes you have already finished following the [First-time setup](https://github.com/PuzzleServer/mainpuzzleserver/wiki/First-time-set-up) instructions.

# Steps
1. (Optional) If you will be doing file uploads, launch the Azurite storage emulator from "C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\Extensions\Microsoft\Azure Storage Emulator\azurite.exe"
1. Make sure Server.Core is your start-up project
1. Make sure your run/play button is set to IIS Express
1. Hit the run button <br />
![image](https://user-images.githubusercontent.com/4121745/215656568-b7fe650d-6834-40da-bf10-1fe07bc65b8d.png)
1. If everything worked, it should take you to the main index.cshtml page, which is a static html that gives a list of all our other puzzle events.

# Creating your own event to test with
1. Go to `http://localhost:44319/events`
2. Click `Create New with demo content` <br />
![image](https://user-images.githubusercontent.com/4121745/215659113-d58740ff-7ccc-4424-bef0-59a50118821a.png)
3. You can now test out your code!<br />
Note that you can switch roles by clicking on the event name on the upper left hand corner and switching between "Admin", "Author", and "Player" mode
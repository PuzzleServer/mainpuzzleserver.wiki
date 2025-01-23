Never done anything with git in your life? New to web development? Don't worry about it!  Follow this step by step guide to get your environment set up and ready to make some puzzles.  This guide will cover software installation, git commands, and testing guidelines. If you need help turning your puzzle content into valid HTML, head over to [our webification guide](https://github.com/PuzzleServer/mainpuzzleserver/wiki/How-to-webify-a-puzzle).

# Tools to download
### **Download Git**
Git is what we use to push all the files from your local machine into our Github repository (repo).  Github IS A COMPLETELY DIFFERENT THING than git.  Github is the website you're currently on and reading this.  Git is a program you will download from [this website](https://git-scm.com/download/win).  The default download should be fine, as well as all the default options during installation.<br>
<br>
If you're worried about using VIM as your default editor and have another program like Notepad++ already installed, you can switch your editor when you encounter this option:  
<br><img src="https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/ab01e9b9-7837-4c09-b42e-ad43c0df94bf"><br>
The only time you'll ever need to use the editor from within Git is when dealing with merge PRs, but if you only plan on using Git for webification, then the way we use it means you won't need to do any merges and thus should never need to worry about this.<br>
### Download Visual Studio Code
This is technically optional, but is very highly recommended because it makes working with PuzzleJS much easier than the alternative, which is applying a command-line flag to your browser.  Visual Studio Code, or VS Code, is available to download from the Microsoft Store, or from [here](https://code.visualstudio.com/download).  Again, the default download and install options should be fine, including any agreements you may need to accept the first time you open VS Code.  
### Install the Live Preview extension in VS Code
1. Opened VS Code --> click the boxes icon in the sidebar to open up the Extensions pane:<br/>
    ![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/9e3b1092-4860-44da-8853-094bcc1d6330)<br/>
2. Search for "Live Preview", and then on its page, click the blue Install button.  Once it's installed, it'll change to say Uninstall: <br/>
    ![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/57139d21-2500-48bb-bb4b-02d04646aa93)<br>
3. Set the extension to open pages in your browser.  Next to the install button, click the gear icon, then extension settings:<br/>
    ![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/c59cc6f1-994e-4c7a-847d-b0dfcd8d87cc)<br>
4. On the settings page, change the "Open Preview Target" option to "External Browser":<br/>
    ![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/c4fa7594-2a7e-4fd8-9fe9-363b6d6aaf2e)<br>

# Get the puzzle repo
1. Our 2025 webification repo is located at https://github.com/tabascq/pd2025-webification. You'll first need Kenny (aka tabascq) to add you as a contributor.  Once you're added as a contributor, you'll either get an email or you can just go directly to that repo in your browser, and it will ask you to confirm that you want to be a contributor.
2. Once you're a contributor, you'll be allowed to clone the repo.  To do that, look for the green Code button, and click it to open the dropdown.  In the dropdown, the default clone method of HTTPS should already be selected, so look for a button to the right of the URL that says "Copy url to clipboard" when you hover over it.  Click it to copy the URL, which you'll need in the next step.  <br/>
    ![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/15992e2b-4776-467b-8b73-9c25dd6378e4)<br>
3. Launch Visual Studio Code, and choose "Clone Git Repository..." on the Welcome screen. Paste the URL you previously copied into the box at the top, press Enter, and continue the clone process by choosing a destination folder. During the clone, a pd2025-webification folder will be added to the destination folder.
4. At this point or any of the future git steps, git may ask you to log into Github.  The easiest way to do this is by choosing the option to log in using the browser, as that will open a regular webpage you can type your Github credentials into.  If you've got 2-factor authentication set up on your Github account, it may be a little trickier, as you might need to use a Personal Access Token instead.  If that's the case, follow the instructions in [this article](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

# Creating and using a branch
Now that you have the files locally, let's assume you want to create a new puzzle. The proper way to do this is to create a new branch in git to do all your work in.
1. Create a branch by clicking on the current branch name ("main") and then typing in a branch name. The branch name should be of the form `user/<your git account name>/your-puzzle-name`, and add something descriptive at the end if it's an edit to an existing puzzle (e.g. `user/tabascq/example-puzzle-beta-feedback`.<br/>
<img width="104" alt="image" src="https://github.com/user-attachments/assets/07290a89-265e-4958-bc6e-187b1c3cdf34" />

2. Make changes to all your files to create or edit your puzzle. See the [webification guide](https://github.com/PuzzleServer/mainpuzzleserver/wiki/How-to-webify-a-puzzle) for puzzle HTML tips.
3. Using the Source Control tab in Visual Studio Code, make a commit by typing a description and pressing Commit. You can do your work in stages, making a commit at important milestones in your progress.
4. Using the icons at the top of the pane, push the changes to the server. This gets your changes in the cloud and also prepares you for a code review (pull request). You can also do this more than once if you like the security of a cloud backup of your work.
5. Once you're fully done, it's time to open a pull request so your changes can be merged into main.  [Note that this doesn't mean you CAN'T make any more changes though; pushing changes to a branch that has an open pull request will automatically add those changes to the pull request.]  Back on the repo website, Github will recognize that you've pushed changes to your branch and will offer a button to open a pull request:
<br><br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/fcf7fa4f-ecee-4840-a075-c861ab34b975)<br>
If for some reason Github doesn't respond to your change, you'll need to either switch to your branch from the dropdown:
<br><br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/61bc69d5-6fd2-4860-8cfc-886b12de0616)<br>
And then click the "Contribute" dropdown to surface the button to open a Pull Request:
<br><br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/f9158ea3-f62e-48df-ba1a-3c93aa4c1ff5)<br>
Or go to the list of all branches and click the ... menu for yours:
<br><br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/4cdab511-f6b1-445b-ad80-b2be6862b534)<br>
6. Once you've got an appropriate title and description, open your pull request and let the repo owner know you're ready for it to be reviewed.  PLEASE DO NOT MERGE YOUR OWN PULL REQUESTS.  The owner may want you to make changes first, and they will also be on the lookout for any merge conflicts, although those should be unlikely unless you're actively working on the same files as somebody else.  
- At any point, you can push new changes into this branch, and the pull request will be updated automatically.  If somebody requests changes, you can also resolve too.
7. When you are ready to work on something else, switch back to the main branch by clicking on the branch name in the lower left of Visual Studio Code and choosing "main" from the dropdown at the top.
8. The main branch will not have your changes until Kenny approves your pull request; once this happens, you can update your main branch by clicking the "pull" icon at the top of the Source Control pane. It's good practice to do this somewhat regularly, as you might also pick up important updates to PuzzleJS etc.
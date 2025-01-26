[Back to the Webification hub](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Webification)

Now that you have the files locally, let's assume you want to create a new puzzle. The proper way to do this is to create a new branch in git to do all your work in.
1. Create a branch by clicking on the current branch name ("main") and then typing in a branch name. The branch name should be of the form `user/<your git account name>/your-puzzle-name`, and add something descriptive at the end if it's an edit to an existing puzzle (e.g. `user/tabascq/example-puzzle-beta-feedback`.<br/>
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
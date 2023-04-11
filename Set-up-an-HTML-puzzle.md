This page describes how to set up a puzzle that uses an HTML page. <br/>
Note: these same instructions can be used for uploading either the puzzle files or the solution files.

# Prerequisites
This assumes you have already completed the "[Step 1: Add the puzzle entry](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Puzzle-setup#step-1-add-the-puzzle-entry)" for your puzzle

# Steps
1. Go to the "Files" page
2. Scroll down to "Materials" and upload a zip of the folder containing your HTML and CSS artifacts. <br/>
It is generally good practice to name the folder the same name as your puzzle so that it doesn't conflict with other materials uploaded by other people
3. Check the box that says "`<- Check this box to automatically extract the contents of zip files in materials or solve tokens into the same directory`"
4. Click "Upload"
![image](https://user-images.githubusercontent.com/4121745/231052685-5c043ca6-f7e6-4aff-9b56-1c814ecb63ff.png)
5. If it was successful, you should see the files under the "materials" section

    <img width="293" alt="image" src="https://user-images.githubusercontent.com/4121745/231053281-479c3352-d7fa-413e-ac01-dce204715c9a.png">
6. Right click on the main HTML file to get the URL
![image](https://user-images.githubusercontent.com/4121745/231053458-80a980fe-e836-4375-9881-d35ea1f646d6.png)
7. Go to the "Details" page and paste that URL into the `CustomURL` section.<br/>
If your HTML file is for the solutions, you can paste it in the `CustomSolutionURL`
![image](https://user-images.githubusercontent.com/4121745/231053645-5319f1b9-9f6e-4591-9c32-a288dc86a658.png)
8. Preferrably, please replace the event number with `{eventId}`, so in the above example we would <br/>convert `https://puzzlehunt.azurewebsites.net/4/Files/ApplestoApples%2Fapples-to-apples.html` <br/>
to `https://puzzlehunt.azurewebsites.net/{eventId}/Files/ApplestoApples%2Fapples-to-apples.html`
9. You will know it was done correctly if you go back to the puzzles page and are able to click the "Link" button.<br/>
You will notice that regular non-HTML puzzles will show up as a "File"
    
    ![image](https://user-images.githubusercontent.com/4121745/231054502-227c5fbe-bd30-4137-a8ed-558f19f04451.png)

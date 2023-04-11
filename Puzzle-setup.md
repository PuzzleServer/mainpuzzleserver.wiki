This page describes how to set up a puzzle as an author.

## Step 1: Add the puzzle entry
1. From the top bar, select the "Puzzles" --> select "Create new puzzle"

    ![image](https://user-images.githubusercontent.com/4121745/218633116-d67fe9fb-5b08-40f2-8c31-e307e3e21f3b.png)
2. Fill in the form to create a new puzzle. Note that only "Name" is required
    - **Name** [required]: the name of the puzzle
    - **Group**: Fill if you want your puzzle to be part of a "group". Players will see puzzles grouped by group on the puzzle list. Hunt uses this for modules
    - **Group order**: The order the puzzle should show up within a specific group.
    - **Type**: The type of the puzzle
        - **Normal** - a normal puzzle that doesn't fall into the other categories. Most puzzles in the event will be this kind of puzzle.
        - **MetaPuzzle** - a meta puzzle that does not win the event. Meta puzzles are puzzles that use answers from other puzzles solve and are generally worth more points than non-meta puzzles.
        - **FinalMetaPuzzle** - a meta puzzle that wins the event
        - **CheatCode** - A puzzle that allows players to skip portions of the meta. Teams that use this will disqualify them from the leaderboard
        - **StartPuzzle** - a special kind of puzzle that we normally use to lock the event puzzles behind (pretty much a special form of Invisible puzzle)
        - **InvisiblePuzzle** - a puzzle meant to never be shown to the user. We generally use them for resources, to set up timing, etc. 
3. If your puzzle was successfully created, you should see a properties page for your newly created puzzle.

    <img width="724" alt="image" src="https://user-images.githubusercontent.com/4121745/218636601-020d58bf-80d8-4fe1-aab2-87e51411bbf1.png">
   
    The rest of the properties are described in the [Puzzle properties defined wiki](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Puzzle-properties-defined), but you can generally ignore them.

    
## Step 2: Upload your puzzle file
Note: If you already have the HTML version of your puzzle, you can follow the instructions on [Set-up-an-HTML-puzzle](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Set-up-an-HTML-puzzle) instead for this step
1. Go to "Files" from navigation bar at top of the properties page --> click "Browse" on "Puzzle file" --> select your puzzle --> Click "Upload"

    ![image](https://user-images.githubusercontent.com/4121745/219321244-150993e8-a07a-42dc-8616-e2ccc854b8a3.png)
2. If the upload has succeeded, you should see the name of your file as a hyperlink under the "Puzzle File" section. You can click on that link to test that everything is set up correctly. If your link does not work, check that your file name DOES NOT include spaces. If your file name does not include spaces and your link still doesn’t work, contact the event admins. 

    ![image](https://user-images.githubusercontent.com/4121745/219321569-0773f7a2-c16e-4b8a-a964-2a3d5987aed7.png)

## Step 3: Add answers and responses
Note that if the user submits an answer that does not match one of the SubmittedTexts you put here, we will respond to them automatically with "Incorrect"
1. Select the "Responses" link at the top of the page --> Click "create new"

    ![image](https://user-images.githubusercontent.com/4121745/219322285-3c9815ab-ff83-4a4b-8db7-26dd5c515d13.png)

2. Fill out the form and hit "Create"

    ![image](https://user-images.githubusercontent.com/4121745/219322626-18d3bff8-e276-4beb-8012-b09ad78226bd.png)
    - **IsSolution**: Check if you want the value of "Submitted text" to be the solution to the puzzle. If it is not checked, and the user submits the "SubmittedText", the answer will be considered a "partial" answer.
    - **SubmittedText**: The text you expect the user to submit<br /> Note that the server will always capitalize any submission inputs and remove all spaces and punctuation.<br /> For example, if you put "Some;   .,,random answer" into the submitted text field, the server will read it as "SOMERANDOMANSWER"

    - **ResponseText**: The response the user will see.
3. If the response is added successfully, you should see it show up on the "Responses" page. From there you can add additional responses. Make sure your puzzle has AT LEAST ONE correct answer (marked as a solution). 
    
    ![image](https://user-images.githubusercontent.com/4121745/219324651-2c54609b-c847-4261-9f3b-f086dedba9d2.png)


## Troubleshooting
- If you are unable to create a puzzle, check that the puzzle name you are using is unique. 
- If you are still having problems creating a puzzle, contact your event admins. 

## What do players see?
<img width="887" alt="image" src="https://user-images.githubusercontent.com/4121745/218636129-7997a704-7de2-4e23-9166-96d272070fcc.png">

- Players only see puzzles with the state "Unlocked"
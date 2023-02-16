This page describes how to set up a puzzle as an author.

## Step 1: Add the puzzle entry
1. From the top bar, select the "Puzzles" --> select "Create new puzzle"

    ![image](https://user-images.githubusercontent.com/4121745/218633116-d67fe9fb-5b08-40f2-8c31-e307e3e21f3b.png)
2. Fill in the form to create a new puzzle. Note that only "Name" is required
    - **Name** [required]: the name of the puzzle
    - **Group**: Fill if you want your puzzle to be part of a "group". Players will see this name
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

    **You did it!** 

    You can get to this page to edit properties by going to "Puzzles" on the top navigation bar, hovering over "Jump to...", and clicking "Edit"
    ![image](https://user-images.githubusercontent.com/4121745/218986994-ab4ec380-afdb-4e00-a010-196ea7742907.png)


### What do the rest of the properties mean?
You can generally ignore the rest of the properties for most puzzles, but here is a description of each if you need to do something more complicated
- **SolveValue**: The amount of points the team gets if they solve the puzzle
- **MinPrerequisiteCount**: The minimum number of prerequisites needed to be considered a puzzle
- **SupportEmailAlias**: The alias of the person you want answering questions about your puzzle. You should only fill this in if you will not be available on the day of the event to support your puzzle.
- **IsGloballyVisiblePrerequisite**: Check if you want your puzzle to be seen as an item on all the event puzzles' prerequisite lists. Generally only used for puzzlehunt.
- **PrerequisiteWeight**: The weight of the prerequisites
- **HintCoinsForSolve**: The number of hint coins the player will receive if they solve the puzzle
- **Token**: The answer token associated with the puzzle. This token will generally be filled for you by the meta puzzle author because meta puzzles often use these tokens to feed into the meta puzzle
- **IsFreeform**: Check if the answer is a freeform answer, meaning that answers are checked manually and are not automatically marked as "wrong" if they do not match an expected response.
- **MinutesOfEventLockout**: Number of minutes the user should be locked out of the puzzle if they submit too many wrong answers
- **MaxAnnotationKey**:
- **PuzzleVersion**: 
- **CustomURL**:
- **CustomSolutionURL**:
- **Description**:
- **PieceMetaUsage**:
- **PieceMetaTagFilter (a Regex)**:
- **PieceTag**:
- **PieceWeight**:
- **Errata**: Errors you want to alert players of. If this field is filled, the players will see an exclamation point next to that puzzle on the puzzle list page. They will see the full errata text on the "submit" page.

    What it looks like on the puzzle list page:

    - ![image](https://user-images.githubusercontent.com/4121745/218639387-f0d8047b-726d-4836-9a1e-db5074eaf0da.png)
    
    What it looks like on the submission page:

    - ![image](https://user-images.githubusercontent.com/4121745/218639320-b497905c-55e9-421e-925c-c4399622b0e8.png)
- **Prerequisites: These puzzles unlock me** - All puzzles added to this list must be solved before the player can see the current puzzle
- **Prerequisites: I help unlock these puzzles** - This puzzle must be solved before the player can see any of the puzzles in this list
- **Authors**: Lists all the authors who are allows to update responses and edit this specific puzzle

## Troubleshooting
- If you are unable to create a puzzle, check that the puzzle name you are using is unique. 
- If you are still having problems creating a puzzle, contact your event admins. 

## What do players see?
<img width="887" alt="image" src="https://user-images.githubusercontent.com/4121745/218636129-7997a704-7de2-4e23-9166-96d272070fcc.png">
- Players only see puzzles with the state "Unlocked"
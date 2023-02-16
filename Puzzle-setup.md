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
   
    The rest of the properties are described in the [Puzzle properties defined wiki](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Puzzle-properties-defined), but you can generally ignore them.

    


## Troubleshooting
- If you are unable to create a puzzle, check that the puzzle name you are using is unique. 
- If you are still having problems creating a puzzle, contact your event admins. 

## What do players see?
<img width="887" alt="image" src="https://user-images.githubusercontent.com/4121745/218636129-7997a704-7de2-4e23-9166-96d272070fcc.png">
- Players only see puzzles with the state "Unlocked"
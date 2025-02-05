[Back to the Webification hub](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Webification)

Do you normally create your puzzles in Publisher and deliver as PDF?  Are you scared about the idea of turning your static puzzle into an interactive webpage?  Don't worry, it's a lot easier than you think!

If you have never written HTML and are interested in an overview, you can optionally take a look at [My First HTML Course](https://github.com/PuzzleServer/mainpuzzleserver/wiki/My-First-HTML-Course) - but if your puzzle is very simple (e.g. some intro text and a grid), you will need none of it.

* [Basic webification steps](#Basic-webification-steps)
* [PuzzleJS](#PuzzleJS)
    * [Intermediate topic: Extracting text from cells into a final answer](#intermediate-topic-extracting-text-from-cells-into-a-final-answer)
    * [Intermediate topic: Background images](#intermediate-topic-background-images)

# Basic webification steps
1. Mark yourself on [the Sharepoint](https://microsoft.sharepoint.com/teams/pdplanning/Lists/2017%20Puzzles/AllItems.aspx) as a webifier for the puzzle (if your name isn't in the list, just use the !!self option)
2. Copy the example puzzle folder in the `puzzles` folder and rename the copied folder for your puzzle (use your puzzle's full name, omit non-alphanumeric characters, and see Style Guide below) while leaving the index.html file inside as index.html
3. Search index.html for `CHANGE_ME` comments and make all the changes they call out.
4. Everywhere possible, use [PuzzleJS](#PuzzleJS), which already does a large amount of the heavy lifting. The example puzzle is prewired to use PuzzleJS, and contains everything you need to get started. When using PuzzleJS, most puzzles can be webified with no additional JavaScript, and you can add as much CSS as you want to get the look you have in mind.
5. Put any extra files your puzzle needs in your puzzle folder; subfolders are OK. Do not add or modify any files in the `resources` folder without talking to Kenny first.
6. Make a branch in Git (if you don't have one already) and commit your changes. After committing to your branch, create a pull request for `main`, and add tabascq (Kenny) as a reviewer. You can put multiple puzzles in the same pull request if desired. If this item is pure gibberish to you, visit [Working with our webification repo](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Working-with-our-webification-repo) for more details!
7. Make a zip file of your puzzle's folder (the one you created in step 2).
8. Log in to the [alpha site](https://aka.ms/pdalpha), and switch to author mode by clicking on the words "Puzzleday Alpha" in the top bar on the page. If you aren't offered a popup including a switch to Author mode, talk to Kenny and he will set you up.
9. If you haven't created this puzzle yet, click on "Puzzles" on the top bar, and then click "Create new puzzle" on that page. Fill in the title and press Create.
10. Click the Files button near the top of your puzzle's Properties page. Upload the zip to the Materials section of your puzzle. If you're replacing any files, delete the existing copies of those files first. Click on the link for index.html and make sure that it works.
11. Go back to the Details page for your puzzle, set AlphaTestsNeeded (in the top right of the properties list) to equal the number of tests you want (usually 2), and click Save Properties. Your puzzle is ready to test!
12. When you're ready to write your solution, do steps 2+ again, except start with the example solution and put it in the `solutions` directory in a folder named `<name of your puzzle folder>-solution`, and upload it to the "Solution Materials and Tokens" section of the Files page of your puzzle (NOT Materials).

# PuzzleJS

[PuzzleJS](https://tabascq.github.io/PuzzleJS) is a JavaScript library primarily written and maintained by Kenny/tabascq that allows for very easy creation of interactive puzzle grids and more. See that link for large numbers of examples.

The example puzzle shows how to use PuzzleJS, and also shows how to use the built-in designer. For simple puzzles, this is all you need to know! Note that every property header in the designer is a link to its documentation, and some properties have recorders that let you just draw the desired visuals in the puzzle grid and then snapshot the result.

PuzzleJS does a lot of the heavy lifting for you: it has built-in undo/redo support, saves its state when the user leaves the page, offers a lot of accessibility, etc. You won't have to write any JavaScript unless you are doing something really advanced, and if you want to change how the puzzle looks you can do that with some basic CSS (see the [Styling Reference](https://tabascq.github.io/PuzzleJS/puzzlejs/reference/reference-styles.html)).

When you're done editing a puzzle in the PuzzleJS designer, scroll down to the Import/Export section, copy the HTML you'll find there, and paste it into your source code at the appropriate spot (where the puzzle you were editing was found).

### Intermediate topic: Extracting text from cells into a final answer

One puzzle that does this is Scene It! This puzzle uses the text handling capabilities of PuzzleJS to automatically extract letters from certain boxes and put them down in a dedicated answer space:
<br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/aedf859c-1792-45a3-aa5f-95a0c1b2c6eb)

Here's what the code to do that looks like:
```html
<html lang="en-us">
...
<body>
<div class="page-div">
    ...
    <div class="content-div online-only">
        <ol>
            <li>
                <video controls height="360">
                    <source src="resources/01.mp4" type="video/mp4">
                    Your browser does not support the HTML video tag.
                </video>
                <div class="puzzle-entry" data-mode="linear" data-text=".#..... #. ... ......#.#" data-extracts="9 28 4 1"></div>
            </li>
            ...
            <li>
                <video controls height="360">
                    <source src="resources/11.mp4" type="video/mp4">
                    Your browser does not support the HTML video tag.
                </video>
                <div class="puzzle-entry" data-mode="linear" data-text="# ... .#....#." data-extracts="25 12 33"></div>
            </li>
        </ol>

        <div class="puzzle-entry" data-mode="linear" data-text="##################" data-extracts="1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18"></div>
        <div class="puzzle-entry" data-mode="linear" data-text="##################" data-extracts="19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36"></div>
    </div> <!-- content-div -->
    <div class="content-div print-only">
        This puzzle contains videos that are only available online.
    </div>
</div>
</body>
</html>
```

Structurally, you can see that each video-text pair is actually an HTML list, although there's no bullet point because it's been taken off via CSS.  The video files are included in the repository alongside the puzzle in a resources folder; if you wanted to use Youtube videos instead, you'd need an iframe instead of a video tag.  You can also see that each text input is its own puzzle-entry div, as is the answer extraction!  Finally, you can see that there are actually two content-div sections, one marked print-only, and one marked online-only.  CSS supports styling printed pages, so all those classes are doing is setting the display property to "none" when this puzzle isn't being viewed using the appropriate medium.  That way, a user doesn't try to print videos!  

To define the puzzles, you see that the text attribute uses a combination of #,., and spaces, where a . is a blank box and a # is a yellow box whose letter will automatically be copied over to a corresponding answer box.  The specific answer box it's tied to is defined by a numbered index, as seen in the extracts attribute.  In fact, there's nothing special about the answer extraction lines; since they don't have user input disabled on them, a user could actually type into them and have it appear under the corresponding puzzle!

### Intermediate topic: Background images
One type of puzzle that uses background images is what we call a "Gridlook" puzzle, for example the puzzle "Picture This".  For that puzzle, clicking on squares will highlight them as a way of marking off which squares you've used:
<br>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/3e4b9387-9481-4d0c-b18b-989aec4de89c)

Besides preparing the background image, the entire puzzle grid was generated by including a single div with the ".puzzle-entry" class.  The library then puts everything into that div.  For the background image, a separate div was used and a background-image CSS property was applied to it.  The rules for this puzzle are all applied as attributes on the puzzle-entry div.  In this case, the "show-commands" enables the undo-redo buttons, the "notext" mode turns off the ability to type into the grid, and the fill classes are what toggles the highlighting when the user clicks a square.  Here's what the relevant parts of the puzzle's code look like:

```html
<html lang="en-us">
<head>
    ...
    <link rel="stylesheet" href="../../resources/puzzle.css"/>
    <script type="text/javascript" src="../../resources/puzzle.js"></script>
    <style>
        .puzzle-entry .cell { height: 133px; width: 130px; }
        .puzzle-entry .cell.used { background-color: #ff00ff40; }
        ...
        .puzzle { 
            margin: 0px; 
            width: 780px; 
            height: 800px;
            background-image: url(picture-this.png); 
            background-size: contain; 
            background-repeat: no-repeat;
        }
    </style>
</head>
<body>
<div class="page-div">
    ...
    <div class="content-div">
        ...
        <div class="center">
            <div class="wrapper">
                <div class="puzzle">
                    <div class="puzzle-entry" data-show-commands="true" data-mode="notext" data-text="6x6" data-fill-classes="unused used"></div>
                </div>
            </div>
        </div>
    </div>
</div>
</body>
</html>
```

First, you can see that the PuzzleJS library is linked using relative links.  That means the file locations when uploaded to the server are the same as when being stored locally.  This is generally a good practice because it means you never have to change those links, and our admin wiki page on [event customization](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Event-Customization) goes over how to set up this structure in more detail.  You will also see that the highlight color is actually defined by the user!  The CSS class that defines the color is what's given to the fill-classes attribute.  

Looking at the background image, you see a couple of properties that operate on the background besides just the image.  Those properties tell the page how much to stretch and repeat (or not to!) the image in order to fill its containing box if the image ends up being a different size than the box.  You also see that it's just a single image, despite being used in a 6x6 grid.  This is mainly done for convenience.  This puzzle could have been made using individual images that were added to the background of each cell in the puzzle grid, but doing it that way would have been more work.

If desired, a puzzle like this can add the property data-drag-draw-spoke="true" to have a visible line drawn on the grid.
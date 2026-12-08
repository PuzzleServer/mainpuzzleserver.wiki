There are several levels possible for metapuzzles. Each level requires more effort but also returns more benefit.

## Level 1: Marking a puzzle as a metapuzzle
On the New Puzzle page, you can mark a puzzle as a metapuzzle or final metapuzzle in the dropdown.
- Metapuzzles default to 50 points, and sort to the end of their group in the Puzzle State Map.
- Final metapuzzles default to 1000 points, and their completion time is the first sorting criteria for event standings.

You can also toggle these flags in a puzzle's Details page, and change the puzzle's point value to something other than these defaults. These metapuzzle flags serve no other function.

If you have a "pure" metapuzzle that only uses puzzle answers and you expect players to track these answers themselves, you could be done, but most metapuzzles that run on our server do more than this.

## Level 2: Awarding tokens (aka "pieces") for puzzle solves

Many of our events trade answer progress for tokens of some form, because it is more flexible with respect to puzzle count. For historical reasons, our server refers to these as **pieces**. These pieces might be plaintext strings that players are supposed to read directly, or might be blobs of JSON-like data that a webpage assembles later.

The general way pieces work is this: A solved puzzle generates some number of points (default is 1), and multiple rewards can be set that require any number of points. It's just a table of "P total points unlocks reward R" values, so there's a lot of flexibility allowed.

In a metapuzzle's "Jump To..." dropdown in author view, select "Pieces". This will take you to a page where these can be filled out. Pieces can be entered/edited one at a time, or added in bulk. The bulk feature is designed such that you can generate copy/paste the data from Excel.

Further customization is available:
- An individual puzzle's number of points can be changed by going to that puzzle's Details page and setting its `PieceWeight` property. 1 is the default value if the property is blank, but any integer can be used.
- If you want some puzzles to contribute to one metapuzzle, some to another, some to both, etc., you can mark the `PieceTag` property on the puzzles and the `PieceMetaTagFilter` on the metapuzzles. The `PieceMetaTagFilter` is a regular expression that can be used to match the tags, and only the puzzles with matches will count towards that metapuzzle. `PieceTag` values are not displayed to players.

### Level 2a: Displaying these pieces in plaintext directly on the puzzle list page

This is a very easy thing to do, but its capability is quite limited and we no longer use it for general purposes.

A puzzle has a `PieceMetaUsage` property, which when set will add a link named "Meta Pieces" in the player's Puzzles view, next to the puzzle title. This links to a page displaying a list of earned tokens. You can configure `PieceMetaUsage` to count puzzles whose Group value matches the meta, or all puzzles in the event. That's it, no frills.

## Level 3: Integrating tokens directly into the metapuzzle page

This is only slightly more complex, but it's more arcane. Some history first: PH20 had a meta sequence for The Play That Goes Wrong that contained a precursor to our current sync mechanism. We no longer use the full sync mechanism, but it also had a way to collect earned tokens and deploy them directly to a puzzle - and we use that part. The tokens are the same ones described above, but the way they are accessed is entirely different.

There is a special controller on the site named `SyncController` which locates an HTML file in the puzzle's Materials section whose name ends with `_client`, and then replaces a special character sequence in that file (`@SYNC`) with a JSON block containing earned tokens. The relevant portion of the JSON block is more or less as follows:

```
{
    tokens: [
        { contents: "<the Contents of one of the pieces you created>" },
        { contents: "<the Contents of another piece you created>" },
        ...
    ]
}
```

and the tokens are in the order that the author provided to the Pieces page. These tokens will not be displayed to the player, and can be as complex as necessary. It is common to have tokens with multiple pieces of data packed into it, such as text, X and Y coordinates, etc. You can choose any packing strategy you like that fits into a JSON string property, and write your own code for unpacking it.

The easiest way to use the system is to do the following:

1. Start as if you are making a normal puzzle.
2. Write code that takes a JSON block in the format described above, and use a temporary block of JSON to bootstrap your code.
3. Fully develop+test your code locally because it is about to get more difficult to do so.
4. Upload your tokens to the Pieces page for the puzzle.
5. Rename your puzzle file from `index.html` to `<puzzlename>_client.html`.
6. Replace your temporary JSON block with `@SYNC`. More specifically, code like this might help: `let data = JSON.parse("@SYNC");`
7. Add this to your puzzle's `head` block: `<base href="https://puzzleserverteststore.blob.core.windows.net/evt<your event's number>/Files/<literally any single-level directory name>/">` - this is the so that relative links to the files in `resources` will actually work as you expect, because the puzzle delivery mechanism is different than usual.
8. Zip your puzzle and deploy it as you usually would.

Note that after deploying the puzzle, its `CustomUrl` property will have a different format than usual. A puzzle using `SyncController` does not get routed through `Files` like a normal puzzle does, it goes through `<puzzle id>/api/Sync/client` instead, which locates the HTML file and performs the `@SYNC` replacement. If you had previously deployed a version of your puzzle any time before Step 5, erase the `CustomUrl` property before performing Step 8.

Note as well that the `base` added in step 7 will make it impossible to access any other files in the puzzle's normal folder. It's best to move these to the event's global `resources` folder instead.

From here, your puzzle will work properly on the site, and will not work locally. If you need to switch back and forth between local and server scenarios for development, you can revert steps 6 and 7 above. This can be accomplished with creative commenting, but it is critically important to not let players get a version of the puzzle with commented-out versions of actual token data. Clear this out before the event starts!

## Level 4: Displaying puzzle progress directly in the puzzle list page

If you want to display event progress in some visual form on the puzzle list page itself, this is essentially a metapuzzle without an answer. This can be done in the following manner:

1. Create a metapuzzle using the technique described in the previous section.
2. Remove the `header-div` from the metapuzzle's HTML - this will never be printed, and removing it removes a layout pop.
3. Copy the `CustomUrl` property of the puzzle and paste it into the event's `PuzzleListCustomHeaderUrl` field, but replace `{puzzleId}` with the actual ID of the puzzle. Note that this means that when migrating from one event to another (e.g. from beta to final), this ID must be updated.
4. Uncheck "IsPuzzle" for this puzzle so that it doesn't display in the puzzle list.

This approach has only been used in one event so far, and the following other changes seemed to help wrangle layout quirks. They may or may not actually be necessary, so take them with a grain of salt.

- Put the following properties on the `body` element: `overflow-x: hidden; overflow-y: hidden; min-width: unset; display: none;`
- Put a `<script>` element at the bottom of the file to finish filling out content (try to not wait for `DOMContentLoaded`), and at the end of that block add `document.body.style.display = "block";`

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
- An individual puzzle's number of points can be changed by going to that puzzle's Details page and setting its PieceWeight property. 1 is the default value if the property is blank, but any integer can be used.
- If you want some puzzles to contribute to one metapuzzle, some to another, some to both, etc., you can mark the PieceTag property on the puzzles and the PieceMetaTagFilter on the metapuzzles. The PieceMetaTagFilter is a regular expression that can be used to match the tags, and only the matches will count towards that metapuzzle. PieceTag values are not displayed to players.

### Level 2a: Displaying these pieces in plaintext directly on the puzzle list page

This is a very easy thing to do, but its capability is quite limited and we no longer use it for general purposes.

A puzzle has a PieceMetaUsage property, which when set will add a link named "Meta Pieces" next to the puzzle title displaying a list of earned tokens. You can ask it to count puzzles whose Group value matches the meta, or all puzzles in the event. That's it, no frills.

## Level 3: Integrating tokens directly into the metapuzzle page

This is only slightly more complex, but it's more arcane.
<describe SyncController>

## Level 4: Displaying puzzle progress directly in the puzzle list page

This is even more arcane. :-)
<describe PuzzleListCustomHeaderUrl>
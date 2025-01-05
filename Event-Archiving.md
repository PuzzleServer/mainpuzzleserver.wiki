This guide gives tips for creating a static copy (just dumb html files, no server or submission support) of an event for hosting on the [Puzzle Archive](https://aka.ms/puzzles).

## Saving the pages

0. Ideally, your puzzles have been created using the other guides on this wiki.  This means that they're either PDFs or are webpages that only reference other files relative to their repo (and of course you have access to that entire repo), meaning no changes will need to be made to the puzzles themselves for hosting, and the puzzles won't need to all be saved individually from their online locations.<br><br>
    * If that's _not_ the case, be careful when saving the puzzles, since not all accompanying files will be saved automatically!  In particular, `src` files for `audio` and `video` tags, or `background-image` files from CSS will need to be individually downloaded from the page as well.<br><br>
1. Besides the puzzles, you'll want to save all player-visible pages from the site that _aren't_ for any individual team.  That means the list of all teams is fine, but the info page for your _specific_ team isn't necessary.<br><br>
    * Any page that's filled with PII (personally identifiable information) like email addresses or individual names of players should be avoided.  Author names are okay though, since we want to give credit to authors!  Player submissions will also _not_ be saved, since that simplifies not needing consent; the archive is mainly about the puzzles!  
    * Most admin-only pages also aren't necessary, including the puzzle state map.  When in doubt, just look at which pages have been saved in past years.<br><br>
2. To save a page, just right-click and Save As.  Don't worry about renaming, we'll do that in a minute.  Make sure you do the "Webpage, Complete" HTML option, not any of the other options, since that will also download accompanying images, styles, etc.<br><br> 
    * For best compatibility, save from a Chromium-based browser like Chrome or Edge.  
    * All pages should be placed in the root folder of whatever event you're saving.  For example, Non-Intern Puzzleday uses the "year.5" nomenclature, so NIPD 2025 would be in `puzzleday\2025.5`.<br><br>
3. Windows, when saving a webpage, will automatically link the folder containing all its supporting files to the HTML file.  For example, when you save "Page.html", you will also see the "Page_files" folder created.  We need to break that link since we'll be manually 















as a good practice, make sure there are no files on the server that aren't user visible.  In other words, only upload files that have links to them

So you've got a puzzle event and you want to make it look fancy!  Here's how you can do that without needing to deploy anything to the website or deal with git.

# TD;DR

These are the 3 (big) steps you'll need to follow in order to create a functional web-based event:
1. Upload [Content](#Content) for the homepage, rules, and FAQ
2. Upload [Styles](#Styles) for the event overall, and optionally for each specific puzzle
3. Upload [Puzzles](#Puzzles) as PDFs or HTML files

Learn more below about what all those files need to do.  

# Content

First, you'll want some content on your homepage, and possibly also rules and a FAQ.  In the past, these were supplied via "Partials", but changing those required checking files into the website's repo and redeploying it, which wasn't ideal.  Then, a set of fields were provided to event admins that let them paste raw HTML into the event properties page.  Those fields still exist, however it is recommended not to use them they're more error-prone than using separate files.  

Instead, you should create stand-alone HTML files that will be embedded on the homepage (and rules and FAQ) via an iframe.  Because these are fully usable files on their own, they can be styled any way you want!  The only requirement is that they must link to a specific javascript file that will size them properly on the embedding page.  The files must be named:
* `home-content.html`
* `rules-content.html`
* `faq-content.html`

Step-by-step, do the following:  
1. Create a new file with the required name and the following content (note the included javascript file):
```
<!DOCTYPE html>
<html lang="en-us">
<head>
    <title>Homepage Content</title>
    <script type="text/javascript" src="https://puzzlehunt.azurewebsites.net/js/embed-resize.js"></script>
</head>
<body>

</body>
</html>
```
2. Add everything else you need to that file. If you're going to use styles, make sure you also add them to that file instead of using a separate file.
3. Navigate to the event's Shared Resources page via site -> Puzzles -> Manage Shared Resources (url is `https://puzzlehunt.azurewebsites.net/{event's UrlString or ID}/admin/Puzzles/ResourceManagement`)
<br/><br/><img width="300" alt="image" src="https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/77a27191-dbd7-4a3c-846e-6818ed1a676a"><br/>
4. Upload the file (no need to zip it up or put it in a sub-folder). It will then become available at `https://puzzleserverteststore.blob.core.windows.net/evt{event's ID}/resources/{filename}.html` and accessible from any page on the event.

Once the file exists, it will automatically be shown when the appropriate page is viewed.  If any updates need to be made, just re-upload the edited file.  If the event property also has content provided, that content will be shown on the page above the standalone file.  Note that in the past, the Partials required setting the HomePartial property of the event.  This property is no longer required and setting it won't affect anything if an event is customized by following these steps. 

# Styles

## Event Styles

In addition to the embedded content above, you can also style the entire rest of the event!  If you upload a CSS file named `global-styles.css` to the Shared Resources page, it will be applied to every page in the event. Besides styling html elements, there are also pre-supplied classes to style specific parts of specific pages.  These classes all end in `-customizable` and are the preferred way of customizing your event.  The full list of classes is as follows:

* `body-customizable` (the body tag of every page)
* `body-content-customizable` (the div immediately inside the body of every page, exclusive of the side margins)
* `announcement-customizable` (the announcement that admins can put at the top of every page, defaults to red)
* `puzzle-title-customizable` (the title of the puzzle on the page that embeds the puzzle content, displayed as an h2)
* `dc-icon-customizable` (the DC icon on the page that embeds the puzzle content, currently an image, useful for overriding the image to be something else uploaded to the Shared Resources and changeable by setting `content:url("image.jpg");` for this class)
* `puzzle-author-customizable` (the author of the puzzle on the page that embeds the puzzle content, prepended by "by" via CSS)








If the CSS file needs to reference any other files, for example fonts, it can do so via relative links like `./fontfile.ttf` or just the filename since all files uploaded to the Shared Resources page are located in the same resources folder mentioned in the url in Step 4 above.  

## Puzzle Styles

Puzzle files also have an additional capability: every puzzle can specify a _unique_ CSS file that will style _only_ that puzzle's embedding page.  This is especially useful for puzzles that want to use the same css file to style both the embedding page as well as the embedded puzzle itself.  This file can be named anything you like, since its name is specified as part of the puzzle properties:
<br/><br/>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/46c1b464-32b5-459f-903c-b294680109b0)<br/>

As implied by the **very important red text** above that field, there are multiple places these files can be located, depending on the file path in that field:
- If a full url (one that starts with https) is provided, it will be used as-is
- If a filename with no path (no / characters or prepending . characters) is provided, it will be assumed to live in the Shared Resources folder
- If a relative url is provided, it will be assumed to live at the same level as the other files in the puzzle materials

This last option must be used with caution.  For more info on how to properly upload and use puzzle materials, continue reading the next section.  

# Puzzles

This is the most important section because there is no event without puzzles to play!  First, in the event properties, make sure puzzle embedding is turned on:
<br/><br/>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/27d479a0-66b3-4206-871a-df69898df848)<br/>

This allows puzzle content to be shown on the same page as the answer submission box.  This works with both PDF puzzles and HTML puzzles, and should only be disabled if the majority of your puzzle files are things like Office documents that a web browser can't natively display.  If you're using HTML files, a specific file structure is recommended to ensure that no files with the exact same path and name exist between puzzles, and that puzzle files can access all material files uploaded alongside them.  

1. In the root folder for your puzzle event, create 3 folders.  The name of the folders for the puzzles and solutions aren't important, but the resources folder MUST be named `resources`.  This allows relative links in the puzzle to files in the Shared Resources on the website to be usable both locally in testing and online once uploaded without any changes to the links.
<br/><br/>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/83c2053e-34cd-4716-8389-e4cba474aaf2)<br/>
2. Every file in your local resources folder will be uploaded to the Shared Resources section mentioned above.  This is useful for shared libraries and styles for every puzzle in your event. One specific file you may want is this javascript snippet, which will allows embedded puzzles to automatically size their embedding frame to avoid double scrollbars on the page. The website is already set up to listen for this message, so simply including this code (in this example, in a file called `resize.js`) is all you need to do:

```
window.addEventListener("message", (e) => {
    if ((e.origin.includes("puzzlehunt.azurewebsites.net")) || (e.origin.includes("localhost"))) {
        e.source.postMessage({ width: document.body.scrollWidth, height: document.body.scrollHeight }, e.origin);
    }
});
```

3. If you _really_ want to get fancy, you can also include code that runs on `DOMContentLoaded` that looks for url parameters `embed=true` and `print=true`, only one of which will be supplied at a time.  

- The embed parameter is applied to the iframe that embeds the puzzle content, and is useful if you want to have extra padding around the puzzle or info like its name and author that's shown by default when the puzzle is viewed on its own but needs to be removed upon load when embedded (since the embedding page already applies padding and shows the puzzle info).
- The print parameter is supplied when the puzzle's print link on the embedding page is clicked or ctrl+p is pressed, which opens the puzzle alone in a new tab. This could be useful if you want the print dialog to open automatically.

4. In the puzzles folder, create a separate folder for each puzzle, where each folder has a different name.  If you are uploading solutions, it is recommended to mirror this structure, but with each folder appended with something like `-solution` so you don't get filename conflicts between puzzle and solution files when they're uploaded together into the materials section of the puzzle.
<br/><br/>![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/f09fa11d-2575-419f-a779-ad55d9de7eec)<br/>
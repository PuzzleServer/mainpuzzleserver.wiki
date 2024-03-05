So you've got a puzzle event and you want to make it look fancy!  Here's how you can do that without needing to deploy anything to the website or deal with git:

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

Once the file exists, it will automatically be shown when the appropriate page is viewed.  If any updates need to be made, just re-upload the edited file.  If the event property also has content provided, that content will be shown on the page above the standalone file.  

# Styles


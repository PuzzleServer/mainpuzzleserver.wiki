Do you normally create your puzzles in Publisher and deliver as PDF?  Are you scared about the idea of turning your static puzzle into an interactive webpage?  Don't worry, it's a lot easier than you think!  If you're new to HTML, start with the basic overview below. Yes, there's some external reading, but the better you understand how webpages work on a fundamental level, the easier it is to know how to put what's in your head onto the screen.  Otherwise, skip down to some of the examples or resources available to make it easy to get past the basic structure and onto the specifics of your puzzle.

# Contents



# HTML Basics

Everything on a webpage is a box.  Images are boxes.  Text is a box.  Even audio is a box, assuming it has playback controls visible somewhere on the page.  All these boxes are nested inside each other, sometimes quite deeply.  How big they are depends on the type of box, its contents, and any extra styling applied via CSS.  We'll cover CSS later, since while it affects how a page _looks_, you'll usually start with just HTML to create the _structure_  and layout of your page.  

Within your HTML code, the type of every box is called a "tag" or "element".  Elements are denoted by <angle brackets>, which means you'll need to do something special if you want to actually display an angle bracket on your page (those are called "escape characters", but you likely won't need to worry about them). The contents of a particular element starts with the <element name>, everything that it contains, and then a matching </element name> with a forward slash / preceding the second tag's name. Remember: every <element> must have a matching </element>! 

Because each element displays a specific type of information in a specific way, it helps to know what the different elements do.  The main ones you'll use are:

### HTML metadata
* `<html>`: This single tag contains the entirety of your webpage.
* `<head>`: Information about your page that's not contained on the page itself lives here.  For example, the text that the browser puts in the tab for this page, links to CSS or Javascript files that your page uses, etc. 
* `<body>`: All the visible contents of your page lives here.

### Basic layout
* `<div>`: A basic box.  On its own it's invisible, but style, contents, or both will fill it to make it as big as it needs to be, or as big as you specify.  By default, a div will take up an entire row of space on your page, so if an outer box contains two divs, one will appear on the next line below the other. This behavior can be changed with CSS.  
* `<span>`: Another basic box.  The main difference between this and a div is that a span will happily live inline with other inline elements like spans, so two spans will need to have line breaks manually put between them if you want them to live on separate lines.
* `<br>`: A line break. Each one of these you put will add another line of vertical space to your page.

### Tables
* `<table>`: A table is an easy way to set up a uniform series of boxes of a specific height and width, optionally with each cell's boundaries marked with a visible border. Tables contain specific elements for each row and column.


Let's look at an example webpage to see how the browser lays out all its boxes:






html learning (mdn, videos)
puzzlejs
past event libraries
examples (picture this 2023, yahtzee 2023, tic-tac-toe 2023, scene it 2023)
other wiki page for repo structure

# Appendix


Do you normally create your puzzles in Publisher and deliver as PDF?  Are you scared about the idea of turning your static puzzle into an interactive webpage?  Don't worry, it's a lot easier than you think!  If you're new to HTML, start with the basic overview below. Yes, there's some external reading, but the better you understand how webpages work on a fundamental level, the easier it is to know how to put what's in your head onto the screen.  Otherwise, skip down to some of the examples or resources available to make it easy to get past the basic structure and onto the specifics of your puzzle.

# Contents



# HTML Basics

Everything on a webpage is a box.  Images are boxes.  Text is a box.  Even audio is a box, assuming it has playback controls visible somewhere on the page.  All these boxes are nested inside each other, sometimes quite deeply.  How big they are depends on the type of box, its contents, and any extra styling applied via CSS.  We'll cover CSS later, since while it affects how a page _looks_, you'll usually start with just HTML to create the _structure_  and layout of your page.  

Within your HTML code, the type of every box is called a "tag" or "element".  Elements are denoted by <angle brackets>, which means you'll need to do something special if you want to actually display an angle bracket on your page (those are called "escape characters", but you likely won't need to worry about them). The contents of a particular element starts with the <element name>, everything that it contains, and then a matching </element name> with a forward slash / preceding the tag's name. Remember: every <element> must have a matching closing </element>! 

## Element list

Because each element displays a specific type of information in a specific way, it helps to know what the different elements do.  The main ones you'll use are:

### HTML metadata
* [`<html>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/html): This single tag contains the entirety of your webpage.
* [`<head>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head): Information about your page that's not contained on the page itself lives here.  For example, the text that the browser puts in the tab for this page, links to CSS or Javascript files that your page uses, etc. Each page has only one head.
* [`<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title): The text that the browser puts in the tab for this page. This tag must be inside the head tag. 
* [`<script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script): Javascript code can be written directly in here instead of being linked from another file. This tag should be inside the head tag. 
* [`<style>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/style): CSS rules can be written directly in here instead of being linked from another file. This tag should be inside the head tag.
* [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link): When using separate CSS files, you link to them using a link tag. You don't do this for Javascript though.  This element should be inside a head tag. This element doesn't need a closing </tag>. 
* [`<body>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body): All the visible contents of your page lives here. Each page has only one body.

Note that once you learn how to use these metadata elements, their use will generally be the same for every page. You'll see how to use them in the examples below, and you can just copy and paste them as a template for all new pages. 

### Basic layout
* [`<div>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div): A basic box.  On its own it's invisible, but style, contents, or both will fill it to make it as big as it needs to be, or as big as you specify.  By default, a div will take up an entire row of space on your page, so if an outer box contains two divs, one will appear on the next line below the other. This behavior can be changed with CSS.  
* [`<span>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/span): Another basic box.  The main difference between this and a div is that a span will happily live inline with other inline elements like spans, so two spans will need to have line breaks manually put between them if you want them to live on separate lines.
* [`<br>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/br): A line break. Each one of these you put will add another line of vertical space to your page. This element doesn't need a closing </tag>. 

### Tables
* [`<table>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table): A table is an easy way to set up a uniform series of boxes of a specific height and width, optionally with each cell's boundaries marked with a visible border. Tables contain specific elements for each row and column.
* [`<tr>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/tr): A row within a table. Rows are defined first, so they'll be directly inside a table element in most cases.
* [`<td>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/td): A cell within a row.  The number of cells in a row defines the number of columns in a table, and it's generally good practice to keep the number of cells per row consistent within a table.
* [`<th>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/th): A special "header" cell, usually used within the first row of a table when you want it styled differently than the rest of the rows.

### Text
* [`<p>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p): A paragraph of text, which usually has extra space after it. Text can also be put directly inside most other elements.
* [`<h1>,<h2>,...<h6>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements): Headers, which are bigger than the regular page text.  By default, there are 6 available levels of headers, with h1 being the biggest. 
* [`<ul>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul): A bulleted list.  Each bullet point is specified by a [`<li>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/li) element directly inside the ul element, and nested lists can be created by putting another ul element inside a li element.
* [`<ol>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ol): A numbered list. The numbers increment automatically, so you don't need to specify them as part of the list items.
* [`<a>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a): A link to another webpage, or another part of the current page. Any text between the <a> tags is what's displayed on the page.  The location of the page, or "URL", is specified as an attribute inside the <brackets of the tag>. See more on attributes below.

### Multimedia
* [`<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img): An image, either supplied by your webpage, or linked from somewhere else on the web. The size can be controlled with CSS. This element doesn't need a closing </tag>. 
* [`<audio>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio): Embeds audio on a page, typically from a supplied file like an MP3. Audio playback controls are usually shown, but can be customized.
* [`<video>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video): Embeds video on a page, typically from a supplied file like an MP4. Video playback controls are usually shown, but can be customized. 
* [`<canvas>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas): A drawing area that's usually populated by running some Javascript code, either once or many times every second to create an animation. This can also be interactive: users can draw in it in different ways, even changing the initial image supplied by the page.
* [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe): A box that embeds an entire separate webpage within yours. This can also be used just on specific pieces of website, for example to embed just a Youtube video or a Google map on your page. 

### Input
* [`<button>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button): A clickable button that can have text displayed on it.  Usually Javascript is used to run some code when a button is clicked, so buttons should only be used if you plan on having some sort of interactivity. 
* [`<input>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input): A generic way of getting user input, although the most common way is with a text box. Browsers often provide standardized controls for many specific types of input, like calendars for picking dates, checkboxes, buttons just like the button element above, file pickers for uploading files, and more. Usually, the data provided by the user is then operated on by Javascript code that's triggered by different user interactions like clicking the mouse or typing on the keyboard. The type of control is specified as an attribute inside the <brackets of the tag>. This element doesn't need a closing </tag>. 
* [`<select>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select): A dropdown list of items, where each item is specified by an [`<option>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option) element inside the select element. 

## Page example

Let's look at an example webpage to see how the browser lays out all its boxes:
![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/7ec3187f-66d1-4b9d-9e95-4b63c880182a)
This page has some text at the top, a box with space inside and outside of it, and then the puzzle itself, which is a few lines of text and a grid of pictures.  

First, to look at the page's code, hit F12 or go to the ... menu and look for a Developer Tools option (it may be hidden under a sub-menu). In the window or panel that pops up, look at the Elements tab:
<img width="670" alt="image" src="https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/a03974b3-a861-4f63-bd39-3315cce77d0f">

Just by following the text on the page, you can see what elements were used to build it. For example, the text at the top with the puzzle name and author is built out of divs and an h1 tag. The grid of images is a table... but where is the image itself coming from? If you expand the style tag, you'll see that it's set completely with CSS! The Developer Tools should also have an option turned on by default to highlight the boxes on the page when you hover your mouse over an element in the Developer Tools window.  

This is the box for all of the text on top of the border:
![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/6c5d32ad-d9d5-42b0-8e58-dedcf3745a4e)
You'll see different colors have been highlighted on the page. Blue is the size of the content itself. Orange is an extra margin that's been applied outside the top of this box via CSS. You can also specify padding, which the browser shows in green, between the edge of the box and the content inside it. 

This is the box for the puzzle content inside the border:
![image](https://github.com/PuzzleServer/mainpuzzleserver/assets/30329717/264e0310-0776-4ce4-b8ea-48dfee130a12)
The border itself is just created on that div with CSS; any box can have its border made visible. The padding inside the box that's limiting the width of the text is shown in green, but you'll see that the white space outside of the box isn't affected by this div.  Instead, it's specified by one of the outer boxes.  

## Attributes

Clearly, there's a lot more that goes into defining a page than just what's between the tags. You can already see a lot of the tags have attributes inside the <brackets>. As mentioned in the list of tags, some elements require certain attributes in order to be useful.  For example, all of the link tags that are bringing in CSS files have the file location specified by an "href" attribute.  The script tag, on the other hand, uses a "src" attribute for the exact same thing.  The list of possible attributes for each tag can be found online in documentation.  

Additionally, all elements support a set of "global" attributes. The one seen here is the "class" attribute.  On its own, class does nothing.  It's primary purpose is to provide a way for CSS to style multiple elements the same way with a single rule.  Each class is essentially a group.  Other useful global attributes include the "id" attribute, which needs to be unique for every element (unlike class), the "style" attribute, which lets you write CSS rules directly in your HTML tag that apply only to that element and all of its contents, and the "title" attribute, which lets you specify popup text when the mouse is hovered over that element. 

## CSS

Once you get your basic page layout set, you'll want to spend a lot of time making it look pretty.  Because some CSS rules can affect the layout of the elements, you might also need to go back and adjust the HTML too.  But what exactly is a CSS rule?  Basically, CSS provides many different ways to specify which elements you want to apply which style values to.  

At the most basic level are all of the different ways you can affect a style value.  These are called CSS "properties".  For example, there's a property for color, and for height, and for margins (like mentioned above!).  A particular group of properties that are all applied together is called a "rule", and the elements that a rule applies to are specified via a "selector".  

In CSS, a rule is enclosed in {curly brackets}, and the selector is placed directly before the brackets. For example, let's say we want to make all p elements red and bold.  We'd write a rule like this:

```css
p {
    color: red;
    font-weight: bold;
}
```

Reading that in English, you'd say that this rule applies two properties to all p elements: it sets their color property to the value red, and it sets the font weight to bold.  You can see that the value you want to set for a particular property is specified after a colon : and each property:value pair in a rule is separated by a semicolon ; and although it's formatted nicely here with line breaks and white space, the white space actually doesn't matter.

Selectors and specificity and cascading

Where things can get complicated is how the browser decides which rules to apply, because multiple rules can be applied to a single element!  And because these rules could be coming from different files, style tags, or style attributes, it can sometimes be difficult to know where exactly an element is getting all of its different styles from.  Luckily, the Developer Tools have a section to help with that.  




Here are just a handful of styles you'll likely use for most of your puzzles:



There are also some powerful layout-affecting properties

values


javascript
html learning (mdn, videos)
puzzlejs
past event libraries
examples (picture this 2023, yahtzee 2023, tic-tac-toe 2023, scene it 2023)
other wiki page for repo structure

# Appendix


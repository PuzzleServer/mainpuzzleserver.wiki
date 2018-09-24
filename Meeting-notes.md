# 9/6/2018

_Note: Line numbers in PRs are given for the edited file and not the original file unless otherwise noted_

### Progress since last week
Kenny set up a linked databases example!
* What changed:
    * He added/edited both puzzles and events pages (added links/buttons and removed some columns)
        * [https://github.com/PuzzleServer/mainpuzzleserver/pull/44](https://github.com/PuzzleServer/mainpuzzleserver/pull/44)
    * He added a way to go from a specific event to the puzzles page filtered to only show puzzles in that event
        * [https://github.com/PuzzleServer/mainpuzzleserver/pull/47](https://github.com/PuzzleServer/mainpuzzleserver/pull/47)
* Dev notes:
    * Removing columns for list pages (where you can see a list of things that are in a database) was just a matter of removing some columns from a pre-generated file
    * Watch out for duplicate file names - right now some of them share names to keep the URLs clean, so don't forget to check which folder the file is in while working in editor
    * When linking to the puzzles page in the code, he had to use /Puzzles/Index to get everything to work (line 44 of file ServerCore/Pages/Events/Index.cshtml in PR 47)
    * In ASP.NET, using "@" causes a switch to code execution instead of just html. One major use is to reference variable (ex. @item.ID)
    * You can pass values from one page to another via variables like 'asp-route-yournamehere' and having a parameter option in the OnGetAsync function for the target page
        * Defining the asp-route variable: PR 47 File  ServerCore/Pages/Events/Index.cshtml Line 44
        * Defining the function parameter: PR 47 File ServerCore/Pages/Puzzles/Index.cshtml.cs  Line 26
        * You can also search 'EventId' in the PR to see how it was used on the Puzzles page
    * Objects are actually references, which required some workarounds, but during the meeting Megan merged a change to fix this
        * If you are making database changes, remember to check the wiki: [https://github.com/PuzzleServer/mainpuzzleserver/wiki/Updating-the-DataModel-and-or-Database-Schema](https://github.com/PuzzleServer/mainpuzzleserver/wiki/Updating-the-DataModel-and-or-Database-Schema)


### State of the union
* We have independent front end sites for events (puzzle hunt / puzzleday)
* We have data models and associated pages
* We have space for tests (Megan will add an example test)

### Overall code notes
Make sure you have the latest 2.1 .Net sdk
* If you set up recently, you should be fine since it was in the instructions
To view database changes, right click on the table and select 'view data'
* That view also allows you to edit the database directly
Performance shouldn't be an issue if we follow basic best-practices
* Use link queries instead of loops
    * Link queries are database queries that join tables and get properties within the query itself instead of getting one set of data and then iterating over that data in the code to get a second set of data
    * Just watch out when using loops to get data - generally it's not a good idea. Especially nested loops. Those hurt
* If you just want one property of an object, you can include it as part of a link query instead of getting the entire object
* Trying to be smart about caching caused a number of problems on the previous site - don't try it until we know we need it
    * Once we have more Megan will run a profiler so we can check site performance and find out where we actually need to optimize
For now, we don't need additional standard libraries
* Our project already has bootstrap, JQuery, JQuery validation, and JQuery validation unobtrusive
* JQuery will ideally address most needs
* If we realize the libraries we have are insufficient (ex. if we need specific hashing to check meta puzzle answers)we'll look at adding more - until then feel free to use anything from the ones already in the project
* Asia is happy to help with JavaScript things - reach out to her if you have questions :D

### Puzzle upload
Puzzle upload is currently done via deployments meaning that authors do not have the ability to self-manage puzzle files. This puts a large burden on tech and becomes a problem in decentralized events (like puzzle hunt).

Proposal: Puzzles should be stored separately and not deployed with code
* An example would be using Azure Blob Storage for the files and referencing them via URL
* There are concerns around puzzles being discoverable before intended, either by players directly or by web crawlers
    * One proposed solution was to create obfuscated URLs to prevent them from being guess-able
        * An issue raised was that associated files (ex. not the puzzle PDF) might need to be referenced by the puzzle PDF, in which case randomly changing URLs would require a lot of manual updating for those files. A counter was that this was mainly an issue for metas, in which case those might be addressable as a special case and could potentially be addressed later
        * Another issue was that we wanted to keep URLs clean and random obfuscated gibberish would work against that
* There were additional concerns about the puzzles being accidentally deleted
    * It would not be good if someone from the team that owns the subscription was doing clean up the day before an event and deleted the storage account because they didn't recognize it
    * Storage accounts can be locked as a safeguard against this
* A note was made that it would be nice to be able to import puzzles / files from the beta to the actual event, but this is not a primary scenario we need to focus on at first
* Morgan is going to continue to investigate and work on this :D

### Goals and timelines
Need for direction & timelines
* Right now, issues are the only direction we have and it's difficult to see the overall trajectory of the project
* A decision on whether or not to use the new site should not be made days before an event. Instead, milestones should be set in advance as checkpoints and if the milestone goals are not met then the next event should instead be run using the old site
    * Some key dates:
        * Puzzleday alpha - January / February
        * Puzzle hunt betas - March / April
    * Time should be set aside for debugging and testing
* Goal and timeline proposal will be brought to the next meeting for group review (Asia, Phil, Jenna)

Suggested changes to existing behavior
* Author powers could be expanded
    * Authors should be able to create puzzles, see a state map for their own puzzles, and edit puzzle answers
    * Batch upload for puzzles / answers would be super helpful
    * Decided there was no need for a 'support author' scenario - they can have full author permissions (note: this does imply that puzzles can have multiple authors)
    * Authors can probably see all team states
* Feature requests
    * For admins, puzzle answers should be hidden by default to avoid spoilers
    * Admins should be able to promote other users to admins
    * Teams / modules as a concept so users can become authors of all at once (similar to CPD's ground teams - could be pizza team for puzzle day or module authors for puzzle hunt)
    * From CPD - regex validation for puzzles
    * From CPD - Hints / errata / clues / answers all editable
    * From CPD - puzzle solves in descending order to help teams figure out which ones to try
* Kenny came in with an awesome sample site map that he's planning on working on :D
    * [https://github.com/PuzzleServer/mainpuzzleserver/issues/53](https://github.com/PuzzleServer/mainpuzzleserver/issues/53)

User groups
* People who run the events (admin, author, logistics)
    * Should include larger focus on author productivity than we've had in the past
* Players
    * Registering / joining team (landing page, matchmaking)
    * Playing in the event
    * Beta testers
* Archive
    * Users viewing / playing older events
    * Not a primary user group - will be targeted later
* Impersonation
    * Organizers need to be able to check things from a player's point of view, but there may be other solutions (ex. having separate pages, having admins join test teams…)

### Open questions
* How will we persist event ID?
    * The general discussion was that event ID is probably special and can be persisted using a mechanism that isn't used for smaller properties
    * Some options were to persist it in a session object or to put it as part of the URL

### Next few weeks
Here's what the team is focusing on next :)
* Jessica - Answer submission / responses
* Kenny - Scaffold menus / data (starting with teams and puzzle states per team)
* Morgan - File upload
* Megan - Authentication (live ID + user, user access / denial)
* Scenarios & timeliens & milestone definition
    * Phil - Player (registration & team-building)
    * Asia - Player (during event)
    * Jenna - Admin / author focus


# 8/15/2018

First meeting!

### Next steps for the team
1. Set up environment
2. Edit the sign-in sheet ([found here](https://github.com/PuzzleServer/mainpuzzleserver/blob/master/hi.md))
3. Select an issue (or create a new one)
4. Fix that issue!
5. Repeat steps 3 and 4 whenever possible :)

### Discussion topics for future meetings

_Meetings for those interested in these topics will happen later_
* Archive structure for hosting previous events
* Deployment model / database deployment
* (possibly) Sign-in / authentication (maybe only need Microsoft verification for Puzzleday, can send link to employee alias)

### Timelines
* Hunt has betas in March / April
* Possilbly could aim for Puzzleday alpha in January / February

### Other things to do
* Set up meeting in 2 weeks (check days for availability)
* Map of the system / documentation
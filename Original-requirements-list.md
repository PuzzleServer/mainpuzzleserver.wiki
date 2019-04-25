***
_Note: we switched to using issues to track work - this list is no longer kept up to date._
***

# P0

_The site won't work if we don't have these_

**Target date: Early January 2019**

**Progress: 30 / 37**

### Tech

_Privacy_
- [x] [Lambert, [PR77](https://github.com/PuzzleServer/mainpuzzleserver/pull/77)] Show cookies policy on site
- [ ] [Manual for now, [#88](https://github.com/PuzzleServer/mainpuzzleserver/issues/88)] Ability to remove / export user data

_Deployment_
- [ ] [Megan, planned [#120](https://github.com/PuzzleServer/mainpuzzleserver/issues/120), [#121](https://github.com/PuzzleServer/mainpuzzleserver/issues/121)] Can deploy / update site to production
- [ ] [Megan, planned [#121](https://github.com/PuzzleServer/mainpuzzleserver/issues/120)] Credentials are managed in a safe way

### Admin & Author

_General_
- [ ] [Partially complete - can act as any role. Remaining [#24](https://github.com/PuzzleServer/mainpuzzleserver/issues/24)] Impersonate player / author [Discussion topic]

_Event_
- [x] [Kenny, [PR44](https://github.com/PuzzleServer/mainpuzzleserver/pull/44)] Create / edit / delete event
- [x] [Jessica, [PR105](https://github.com/PuzzleServer/mainpuzzleserver/pull/105)] Stop / start event

_Teams_
- [x] [Jeremy, [PR109](https://github.com/PuzzleServer/mainpuzzleserver/pull/109)] Open / close team registration
- [x] [Kenny, [PR58](https://github.com/PuzzleServer/mainpuzzleserver/pull/58)] Add / view / edit / delete teams (including manual small team combination)
- [x] [Jenna, [PR84](https://github.com/PuzzleServer/mainpuzzleserver/pull/84)] Add / view / remove players within teams (including manual small team combination)
- [x] [Kenny, [PR61](https://github.com/PuzzleServer/mainpuzzleserver/pull/61)] View / edit team puzzle states (including lockouts)
- [x] [Kenny, [PR58](https://github.com/PuzzleServer/mainpuzzleserver/pull/58)] Contact specific teams via e-mail (can just show team e-mails to admins on website)
- [x] [Jenna, [PR98](https://github.com/PuzzleServer/mainpuzzleserver/pull/98)] Contact specific / all players via e-mail (can just show player e-mails to admins on website)
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] View team standings

_Puzzles_
- [x] [Kenny, [PR38](https://github.com/PuzzleServer/mainpuzzleserver/pull/38)] Add / edit / remove puzzles
- [x] [Morgan, [PR71](https://github.com/PuzzleServer/mainpuzzleserver/pull/71)] Add puzzle files
- [x] [Jessica, [PR60](../pull/60)] Add puzzle solutions / responses
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] View puzzle states per puzzle (including most / least solved)
- [ ] [Morgan, planned [#87](../issues/87)] Manually release puzzle waves
- [x] [Kenny, [PR93](https://github.com/PuzzleServer/mainpuzzleserver/pull/93)] Edit puzzle dependencies

### Player

_General_
- [x] [Jenna, [PR163](https://github.com/PuzzleServer/mainpuzzleserver/pull/163)] View event info with or without an account (logistics, what to expect / what type of puzzles will be in the event, how scoring works, how winning works / what you win, rules & FAQ)

_Account_
- [x] [Megan, [PR82](https://github.com/PuzzleServer/mainpuzzleserver/pull/82)] Log in to an existing account
- [x] [Megan, [PR82](https://github.com/PuzzleServer/mainpuzzleserver/pull/82)] Sign out of existing account
- [x] [Megan, [PR82](https://github.com/PuzzleServer/mainpuzzleserver/pull/82)] Create a new account
- [ ] [[#22](https://github.com/PuzzleServer/mainpuzzleserver/issues/22)] Verification of employee alias
- [ ] [[#88](https://github.com/PuzzleServer/mainpuzzleserver/issues/88)] Delete account (and forget user in database)

_Teams / Players_
- [x] [Morgan, [PR158](https://github.com/PuzzleServer/mainpuzzleserver/pull/158)] Create a new team (should add player to the team)
- [x] [Morgan, [PR158](https://github.com/PuzzleServer/mainpuzzleserver/pull/158)] Team members can invite new players to a team
- [x] [Morgan, [PR158](https://github.com/PuzzleServer/mainpuzzleserver/pull/158)] Players can join teams
- [x] [Jenna, [PR155](https://github.com/PuzzleServer/mainpuzzleserver/pull/155)] Remove players from team (note: should not remove player's account, just their team membership)
- [x] [Jenna, [PR155](https://github.com/PuzzleServer/mainpuzzleserver/pull/155)] Leave team (note: should not remove player's account, just their team membership)
- [x] [Jenna, [PR84](https://github.com/PuzzleServer/mainpuzzleserver/pull/84)] View _all_ players within the player's team
- [x] [Jenna, [PR155](https://github.com/PuzzleServer/mainpuzzleserver/pull/155)] View team details

_Puzzles_
- [x] [Kenny, [PR66](https://github.com/PuzzleServer/mainpuzzleserver/pull/66)] View all unlocked puzzles + team solve state
- [x] [Jessica [PR60](https://github.com/PuzzleServer/mainpuzzleserver/pull/60)] Submit puzzle answer
- [x] [Jessica [PR60](https://github.com/PuzzleServer/mainpuzzleserver/pull/60)] View past puzzle submissions and responses
- [x] [Lambert, [PR101](https://github.com/PuzzleServer/mainpuzzleserver/pull/101)] View lockout notice on puzzle page

# P1

_We're going to get a lot of 'feedback' (complaints) if we don't have these, but it will work_

**Target date: Possibly March 2019**

**Progress: 9 / 34**

### Tech

_General_
- [ ] [[#191](https://github.com/PuzzleServer/mainpuzzleserver/issues/191), [#185](https://github.com/PuzzleServer/mainpuzzleserver/issues/185)] Key usability improvements
- [ ] [[#190](https://github.com/PuzzleServer/mainpuzzleserver/issues/190)] Accessibility (player-focused)
- [ ] [[#175](https://github.com/PuzzleServer/mainpuzzleserver/issues/175)] Custom 404 / unauthorized page

_Deployment_
- [ ] [[#15](https://github.com/PuzzleServer/mainpuzzleserver/issues/15)] Automated deployments
- [ ] [[#176](https://github.com/PuzzleServer/mainpuzzleserver/issues/176)] Staging & production (note: platform dependent)

### Admin & Author

_General_
- [ ] [Jenna, in progress [#186](https://github.com/PuzzleServer/mainpuzzleserver/issues/186)] Add / edit / remove authors and admins
- [ ] [[#11](https://github.com/PuzzleServer/mainpuzzleserver/issues/11)] Define non-puzzle states (ex. pizza, live events, etc)

_Teams_
- [ ] [[#164](https://github.com/PuzzleServer/mainpuzzleserver/issues/164)] Have special test teams that are hidden & don't count against team count
- [x] [Kenny, [#165](https://github.com/PuzzleServer/mainpuzzleserver/issues/165)] Edit the sort order for team standings
- [ ] [[#166](https://github.com/PuzzleServer/mainpuzzleserver/issues/166)] Contact all / specific teams via notification
- [x] [Jenna, [PR98](https://github.com/PuzzleServer/mainpuzzleserver/pull/98)] View player to team map
- [ ] [[#193](https://github.com/PuzzleServer/mainpuzzleserver/issues/193)] View / edit team non-puzzle states (ex. pizza, live events, etc)
- [ ] [[#167](https://github.com/PuzzleServer/mainpuzzleserver/issues/167)] View all team schedules

_Puzzles_
- [ ] [Morgan, in progress [[#169](https://github.com/PuzzleServer/mainpuzzleserver/issues/169)]] Add / edit / remove puzzle errata and hints
- [ ] [[#170](https://github.com/PuzzleServer/mainpuzzleserver/issues/170)] Edit puzzle type (t-shirt, live event / scheduled, pre-event)
- [ ] [Morgan, in progress [#87](https://github.com/PuzzleServer/mainpuzzleserver/issues/87)] Define puzzle waves
- [ ] [Morgan, in progress [#87](https://github.com/PuzzleServer/mainpuzzleserver/issues/87)] Automatic puzzle wave release
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] Puzzle state map filtered to team / author puzzles
- [x] [Kenny, [PR148](https://github.com/PuzzleServer/mainpuzzleserver/pull/148)] Puzzle state map includes team filter
- [ ] [Morgan, in progress, [#17](https://github.com/PuzzleServer/mainpuzzleserver/issues/17)] Define puzzle wave unlock conditions (besides event start)
- [x] [Jeremy, [PR74](https://github.com/PuzzleServer/mainpuzzleserver/pull/74)] View puzzle feedback

### Player

_General_
- [ ] [Jessica, in progress [#172](https://github.com/PuzzleServer/mainpuzzleserver/issues/172)] Ask questions by e-mailing organizers
- [ ] [[#166](https://github.com/PuzzleServer/mainpuzzleserver/issues/166)] View notifications
- [ ] [[#172](https://github.com/PuzzleServer/mainpuzzleserver/issues/172)] Request help (general or puzzle-specific)

_Teams / Players_
- [ ] [[#173](https://github.com/PuzzleServer/mainpuzzleserver/issues/173)] Advanced team management (add / edit team captains or other general measures to avoid team drama)
- [ ] [[#193](https://github.com/PuzzleServer/mainpuzzleserver/issues/193)] Send direct sign-up link to team
- [ ] [Discussion] View list of all teams (possibly only if signed in)
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] View team standings
- [ ] [[#167](https://github.com/PuzzleServer/mainpuzzleserver/issues/167)] View my team's schedule
- [ ] [Discussion] Show list of all players (may not be allowed / may need players to mark profile as public)

_Puzzles_
- [x] [Jeremy, [PR74](https://github.com/PuzzleServer/mainpuzzleserver/pull/74)] Give puzzle feedback (especially for betas)
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] View fastest puzzle solves
- [x] [Kenny, [PR76](https://github.com/PuzzleServer/mainpuzzleserver/pull/76)] View puzzle solve counts (to find commonly solved puzzles)
- [ ] [[#169](https://github.com/PuzzleServer/mainpuzzleserver/issues/169)] Show puzzle notes (errata, hints - both for individual puzzles and for puzzle list view)

# P2

_These would make things easier for everyone but are by no means required_

**Target date: N/A**

**Progress: X / 19**

### Tech

_General_
- [ ] General UX polish

### Admin & Author

_General_
- [ ] Impersonate an author / view site as test author [Discussion topic]

_Event_
- [ ] Define site themes per event (ex. banner color, icons, etc)
- [ ] Edit FAQ pages via website instead of via code changes
- [ ] Show / hide switch for event standings (can be turned on / off even during event)

_Teams_
- [ ] Contact sets of teams
- [ ] Edit team schedules

_Puzzles_
- [ ] [[#20](../issues/20)] Website support for meta tokens / set-up
- [ ] Add auto-hints for puzzles
- [ ] Automatic puzzle validation (no conflicting names, etc.)

### Player

_Account_
- [ ] [[#22](../issues/22)] Associate / change / remove the Microsoft Account associated with the player account (including e-mail verification, alias link expires every event)

_Teams / Players_
- [ ] Find players for your team (mark team as accepting players, view players looking for a team, approve / reject team requests, etc.)
- [ ] Find a team (mark player as looking for a team, view teams accepting players (and possibly team captains), apply for team, approve / reject team offers, etc.)
- [ ] Remind signed-in player if they are not on a team
- [ ] Recover code by entering e-mail on site (if one is not available, show that message instead)
- [ ] Show 'notification read' status based on player instead of based on team

_Puzzles_
- [ ] View puzzle schedule on the puzzle page / list pages
- [ ] Request a hint for a specific puzzle
- [ ] Include 'in progress' and 'new' as puzzle states (based on submissions)

# P3

_These are cool ideas that would be interesting to add in if there's time_

**Target date: N/A**

**Progress: X / 9**

### Tech

_General_
- [ ] Mobile-responsive site

### Admin & Author

_Puzzles_
- [ ] Import puzzles from previous events

### Player

_Account_
- [ ] Add / remove additional e-mails at which the player should be notified

_Teams / Players_
- [ ] Allow teams to invite more players than can be added to the team & provide a way to deal with conflicts (either by blocking players at the limit or having the team captain deal with it)
- [ ] Notify player of pending invites if they log in with an e-mail that has a pending invitation
- [ ] View team notes (freeform text customized by each team)
- [ ] Mark player state (asleep, eating, working on X puzzle)

_Puzzles_
- [ ] Add / edit / mark additional puzzle states (printed, current player, custom checkbox columns)
- [ ] User-based puzzle states (seen / new)
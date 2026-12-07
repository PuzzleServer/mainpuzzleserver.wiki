Live event schedules can be generated on the website by an admin (author data input for each puzzle is the long term plan, then an admin will run the logic when all authors have entered their information).

There are two types of live events - scheduled & unscheduled. Unscheduled events provide the same event time and reminder timing for all teams. Scheduled events provide a specific time (or time block) for each team.

All events have the following required fields:
- Name
- Associated Puzzle Id
- Location
- Event Start Time (UTC) and Event End Time (UTC)
- Whether or not the event is scheduled

In addition, any event can have a short description and a set of reminders. The reminders are tied to a trigger that sends notifications to the relevant teams (all teams for unscheduled and teams in that time slot for scheduled).
The reminders in the form of time offsets, meaning they specify how many minutes before a specific time occurs.
- OpeningReminderOffset - how long before the event opens to send a reminder (unscheduled events only, defaults to 15 min)
- ClosingReminderOffset - how long before the event closes to send a last call (all events, defaults to 30 min, should be increased if the event takes longer than 15 minutes to complete)
- FirstReminderOffset - how long before a team's scheduled time to send a reminder (scheduled only, defaults to 30 min)
- LastReminderOffset - how long before a team's scheduled time to send a second reminder (scheduled only, defaults to 15 min)

Scheduled events require additional information in order to run the scheduling logic.
- Number of Instances - how many instances start at the same time? (Not how many are running total, so asynchronous start times use 1 instance)
- Time per Slot - how long it takes to complete the event and do the reset
- Teams per slot - how many teams should be assigned to a single slot

There are a few different ways to use these properties.
- Events that need to spread people out but don't require an exact number can set the number of teams to however many teams can comfortably work simultaneously, number of instances to one, and time per slot to the time it takes for a team to finish the event (plus some buffer to prevent backups). This is equivalent to a block schedule and can be displayed as either "show up at x time" or "show up between x time and x+y time." (Note that right now this is a manual change in the mail merge, not a website feature, the website will display the start time for the team on their schedule page & relies on the description to explain that it's a block.)
- Events that need to have a specific number of people at an instance (e.g. escape rooms) can set instances to 1, number of teams to the number of people needed for an instance, and divide the time it takes to complete the event by the number of instances for TimePerSlot. This creates a staggered start time (so an event that takes 30 minutes and has 3 instances would put 10 in TimePerSlot and a new set of teams would show up every 10 minutes), which can mitigate a lot of issues with early/late/no-show teams.

Once teams are locked for the event an admin can run the live event schedule generator. This creates a schedule based on the complete list of teams and live events in the database. The currently implemented options for team sorting are random or random + large teams get scheduled first, this allows events with a long tail of small teams to reduce no-shows early in the day and potentially allow events to end early when teams combine. The teams are reshuffled between every event schedule, which increases fairness and reduces (but doesn't eliminate) the changes of overlapping scheduled events. Important note - this logic was built on the idea of a 100+ team system, where it works fairly well. With recent numbers (<50 teams) overlaps are inevitable and more logic options are in the works to mitigate that.
 
Once the schedule has been created the players can see their team's schedule on the Team/LiveEventSchedule page, which is linked from the puzzles list for any events that have live event schedule entries in the database.

There is currently no UI for these systems other than the button that regenerates the schedule and the one that creates a csv output. These can be found by navigating to {eventId}/admin/Events/LiveEventManagement (not currently linked anywhere since it's not in shape for general usage). Standard CRUD pages are in the works.

 
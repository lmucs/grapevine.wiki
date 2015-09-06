# Idea for Event Objects

Some information should be extractable from all posts/tweets sharing an event. These must be included in the event object. Event objects *MUST* have the following properties:
* Title (What is going on)
* Date(mm/dd/yyyy)
* Who shared the event
* Status: Going to happen, Happening Right Now, Already Happened, Cancelled?
* Time Until Event?
* Reference to original post/tweet?

Some information is not available/applicable for all events. 
Event objects can optionally have the following properties:
* Location
* Tags (food, sports, deadline, etc)
* Start Time (hour, min)
* Duration (requires the start time field)
* Repetition? (Does the event repeat in a regular way?)

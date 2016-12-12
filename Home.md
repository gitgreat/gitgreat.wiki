Welcome to the gitgreat wiki!

FRIENDS is a collaborative event planner designed to make group event-planning easy. Users can sign into their group channel (not-implemented yet), create events that others can view, and coordinate event details with other users online. Features include a contribution list (eg. dishes for a potluck or items for roadtrip), a photohub, and a reminder system that will ping specific users with reminders at a certain time. Other features in progress include a tool to help groups draft and manage carpool groups based on the locations of carpool drivers and passengers.

## Features
### View channel events
* The homepage should display the eventList for the channel sorted by 'upcoming' and 'completed'.
* When the homepage is loaded, a get request will be sent to the '/eventTable' endpoint, and the appropriate request handler will retrieve the eventList from the db and populate the eventList component on the homepage. 

### Create an Event
* Navigate to the Create-Event tab on the homepage. Fill in the event name, date, and location, and submit the event information.
* On submission of the form, a post request will be sent to the '/eventTable' endpoint, and the appropriate request handler will insert an eventTable model into the events table in the db. 

### View event details
* Click on an event on the homepage to view event details and event planning tools. Clicking on an event planning tool should bring up the appropriate view. 

### View and post to the contribution list
* When the contribution tab within event details is loaded, a get request will be sent to the '/itemlist' endpoint, and the appropriate request handler will retreive the contribution list from the db and populate the itemList table.
* To add an item to the contribution page, fill in the item, the owner, and the cost of the item, and submit the item information.
* On submission of the form, a post request will be sent to the '/itemList' endpoint, and the appropriate request handler will insert a itemList model into the itemlist table in the db. The item will be associated with the specific event, and upon refresh of the event's event details page, the itemlist table should display the new item.

### Add and view reminders
* When the reminder tab within event details is loaded, a get request will be sent to the '/reminders' endpoint, and the appropriate request handler will retreive the reminder list from the db and populate the reminder table.
* To add a reminder to the contribution page, fill in the phoneNumber, the msg, and the date of the reminder, and submit the item information.
* On submission of the form, a post request will be sent to the '/reminders' endpoint, and the appropriate request handler will insert a reminder model into the reminders table in the db. The reminder will be associated with the specific event, and upon refresh of the event's event details page, the reminderTable should display the new reminder.
* A cronjob is running in the server periodically and will pick up the next reminder to be sent out from the db. If the date of the retrieved reminder has passed, the text message will be sent out and the reminder entry will be deleted from the database.

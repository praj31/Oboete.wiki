## Reminder

Used to store the data of an event. The event data is added from the Add Reminder screen and modified on the Edit Reminder screen. The List Reminder screen consumes this data to display the event's details.

| Property | Datatype | Purpose | Example | Required | Default | Constraint |  
|----------|----------|---------|---------|----------|---------|------------|
| title | string | the title of the event | Doctor's Appointment | true | empty | up to 40 characters |  
| description | string | the description of the event or a note | Ask doctor regarding the change of prescription | false | empty | up to 140 characters | 
| date | Date | the date of the event | March 10, 2023 | true | today's date | today's or future date only |  
| time | Date | the time of the event | 01:00 PM | true | current time | future time only |
| interval | number | time interval in minutes at which the alarms will ring | 10 | true | 0 | up to 60 |
| repeat | number | frequency of alarms  (pre-snooze) | 3 | true | 0 | up to 10 |
| alarmType | string | the type of the alarm ["One-time" or "Meta"] | One-time | true | One-time | can only select one of the two options |
| alarmSound| string | the type of the sound of alarm | Sound1.mp3 | true | Sound1.mp3 | can only select one of the given options |
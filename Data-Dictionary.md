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


---------------------------------------------------------------------------------------------------------------------------------------------------------

## Notification 
Used to configure the notification for a reminder. The notification will be displayed on the user's device as a reminder.

Property | Datatype | Purpose | Example | Required | Default | Constraint
-- | -- | -- | -- | -- | -- | --
channelId | string | the ID of the notification channel | my_channel_id | true | N/A | N/A
title | string | the title of the notification | Forgetting something? | true | N/A | up to 40 characters
message | string | the message of the notification | Write it in app ! | true | N/A | up to 140 characters
date | Date | the date and time to display the notification | new Date(Date.now() + 3 * 60 * 60 * 1000) | true | N/A | future date and time only
allowWhileIdle | boolean | whether to show the notification even if the device is in idle mode | false | false | false | N/A
repeatType | string | the type of repetition for the notification | hour | false | N/A | hour, minute, or day
repeatTime | number | the frequency of repetition for the notification | 3 | false | N/A | positive integer



---------------------------------------------------------------------------------------------------------------------------------------------------------

## **Alarm**
The alarm object is used to create or update an alarm. The object contains the following properties:

Property | Datatype | Purpose | Example | Required | Default | Constraint
-- | -- | -- | -- | -- | -- | --
title | string | The message that will be displayed when the alarm triggers. | Reminder message | true | empty | Up to 140 characters.
message | string | The title of the reminder that will be displayed with the alarm. | Title | true | empty | Up to 40 characters.
sound_name | string | The name of the sound file that will play when the alarm triggers. | selectedSound.mp3 | false | 'sound1.mp3' | Available options only.
channel | string | The ID of the notification channel that the alarm will be posted on. | my_channel_id | false | 'default' |  
small_icon | string | The name of the small icon that will be displayed with the notification. | ic_launcher | false | 'ic_launcher' | Available options only.
has_button | boolean | Determines whether or not a snooze button will be displayed with the notification. | true | false | true |  
data | object | Custom data that can be attached to the notification. | {message: title} | false | null |  
volume | number | The volume of the alarm sound. | 1.0 | false | 1.0 | Should be between 0.0 and 1.0 inclusive.






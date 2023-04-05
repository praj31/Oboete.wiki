## Toast
### **Function Name: displayToast**

Input Parameters:

- type: string (possible values: 'success', 'error', 'warn')
- title: string
- description: string
- Output: None (displays a toast message on the screen)

Function Description: 
- This function takes in three parameters - type, title, and description - and displays a toast message on the screen based on the type parameter.

Artifacts Produced:

Toast message displayed on the screen with the following properties:
- type: type of alert (SUCCESS, DANGER, WARNING)
- title: title of the toast message
- textBody: description of the toast message
- autoClose: duration in milliseconds for the toast message to automatically close
Example Usage:
```
displayToast('success', 'Success!', 'Your reminder has been updated.');
```

---------------------------------------------------------------------------------------------------------------------------------------------------------

### **Function Name: displayAlert**
Input Parameters:

- type: string (possible values: 'success', 'error', 'warn')
- title: string
- description: string
- close: string (label for the close button)
- Output: None (displays an alert dialog on the screen)

Function Description:

- This function takes in four parameters - type, title, description, and close - and displays an alert dialog on the screen based on the type parameter.

Artifacts Produced:

Alert dialog displayed on the screen with the following properties:

- type: type of alert (SUCCESS, DANGER, WARNING)
- title: title of the alert dialog
- textBody: description of the alert dialog
- button: label for the close button

Example Usage:
```
displayAlert('error', 'Error!', 'Something went wrong.', 'Close');
```

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Notification
### **POST schedulePushNotification**
Input Parameter(s)
- title (string): The title of the alarm reminder
- minutes (string): The minutes of the alarm
- date (string): The date of the alarm in YYYY-MM-DD format
- selectedSound (string): The sound of the reminder or if not selected then it will assign default

Operation(s)

- making a trigger variable and eliminating seconds and milliseconds
- alDate will save parsed date value of trigger variable
- setAlarm data function for scheduling the alarm by entering all the data

Artifact(s) Produced
- reminderMessage: saving a custom message or a default one if there are no repetitions

Output Parameter(s)
- setAlarmData (object): An object containing new alarm values.

---------------------------------------------------------------------------------------------------------------------------------------------------------


### **POST cancelScheduledPushNotification**
Input Parameter(s)
- id (string): The id of the alarm reminder to delete

Operation(s)

- deleting the alarm with the id.


Artifact(s)
- None

Output Parameter(s)
- None


---------------------------------------------------------------------------------------------------------------------------------------------------------


### **POST checkNotificationPermissionFunc**
Input Parameter(s)
- None

Operation(s)

- Checks for the notification permission on the phone


Artifact(s)
- notificationAccess: saves the status of the permission given.

Output Parameter(s)
- returns notificationAccess(boolean)



---------------------------------------------------------------------------------------------------------------------------------------------------------


## Alarm
### **POST loadAlarmListeners**

Input Parameter(s)
- None

Operation(s)

- Adds event listeners for 'OnNotificationDismissed' and 'OnNotificationOpened' events
- Logs a message to the console when the events are triggered
- Stops the alarm sound when the events are triggered

Artifact(s) Produced
- None

Output Parameter(s)
- None

**POST setupAlarms**

Input Parameters:

- title (string): The title of the alarm reminder
- date (string): The date and time of the first alarm in format 'YYYY-MM-DD hh:mm A'
- interval (number): The interval between alarm repeats in minutes
- repeat (number): The number of times the alarm should repeat
- selectedSound (string): The name of the sound to play when the alarm goes off

Output Parameters:

- success (boolean): A boolean indicating whether the alarms were successfully scheduled
- alarms (Array): An array of strings representing the IDs of the scheduled alarms

Artifacts Produced:

- alarms (Array): An array of strings representing the IDs of the scheduled alarms

Operations:

- If interval is 0, set repeat to 0 to prevent repeated alarms from being scheduled
Loop through each repeat and call schedulePushNotification to schedule the alarm
Push the ID of each scheduled alarm to the alarms array
- If an error is caught, cancel any scheduled alarms and return an empty array

**Example:**

Input:

- title: "Appointment"
- date: "2023-04-15 10:30 AM"
- interval: 5
- repeat: 3
- selectedSound: "sound1.mp3"

Output:

- success: true
- alarms: ["1", "2", "3"]

Artifacts:

- alarms: ["1", "2", "3"]

 Note: The actual IDs of the scheduled alarms may differ from the example output.

---------------------------------------------------------------------------------------------------------------------------------------------------------


### **POST checkAlarmValidity**
It checks the validity of the alarm based on the provided date, interval, and repeat values. It returns a boolean value indicating whether the alarm is valid or not. The alarm is considered valid if the current date and time is less than or equal to the date and time of the last occurrence of the alarm.

Input Parameters:

- date (string): A string representing the date and time of the first occurrence of the alarm in the format "YYYY-MM-DD HH:mm A".
- interval (number): A number representing the interval in minutes between consecutive occurrences of the alarm.
- repeat (number): A number representing the number of times the alarm should repeat after the initial occurrence. A value of 0 means the alarm should only occur once.

Output:
Returns a boolean value indicating whether the alarm is valid or not.


Artifacts Produced:

None.



---------------------------------------------------------------------------------------------------------------------------------------------------------


### **POST deleteAlarms**

Input Parameter(s):

- id (string): ID of the reminder to be deleted

Output Parameter(s):
- None

Artifact(s) Produced:
- None

Operation(s):

- Retrieve the reminder using getData function with the input id
- Get the list of alarms from the reminder
- Loop through the alarms and cancel each scheduled push notification using cancelScheduledPushNotification function
- The reminder is now deleted and the alarms are canceled. No output parameter is returned as the function is only responsible for deleting the alarms.

---------------------------------------------------------------------------------------------------------------------------------------------------------




### **POST updateAlarms**

Input Parameter(s):

- title: string
- date: string (ISO 8601 format)
- interval: number (minutes)
- repeat: number
- id: string
- selectedSound: string


Operation(s):

- Deletes existing alarms associated with the given ID
- Removes the ID key from storage
- Schedules new alarms based on the input parameters
- Returns an array of alarm IDs


Artifact(s) Produced:

```
{
  alarms: Array[string]
}
```

Output Parameter(s):

```
{
  success: boolean,
  message: string
}
```

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Storage

### **POST storeData**

Input Parameter(s)
- value: Reminder

Operation(s)
- Adds a property key (uuid.v4)
- Augments key to be key + "_" + date

Artifact(s) Produced
```
{
  datetime: string
  title: string
  interval: String
  repeat: String
  sound_name: String
  alarms: Array[number]
  note: string
  alarmType: string,
}
```


Output Parameter(s)
```
{
  success: boolean
  key: string
}
```

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET getData**

Input Parameter(s)
- key: string - key of the reminder object to retrieve

Operation(s)
- Retrieves the reminder object from AsyncStorage using the provided key

Artifact(s) Produced
```
none
```

Output Parameter(s)

If the key exists in AsyncStorage:
```
{
key: string
datetime: string
title: string
note: string
alarmType: string
}
```

If the key does not exist in AsyncStorage:
```
none
```
Note: The output parameter is returned as a Promise since the AsyncStorage operation is asynchronous.

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET getAllKeys**

Retrieves all keys from AsyncStorage.

Input Parameter(s)
- None

Artifact(s) Produced
```
none
```

Output Parameter(s)

Returns an array of strings representing all the keys in AsyncStorage. If there are no keys, an empty array is returned.

```
[
  key1: string,
  key2: string,
  ...
]
```
Note: The output parameter is returned as a Promise since the AsyncStorage operation is asynchronous. If there is an error during the retrieval of keys, the function returns null.

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET getAllToday**

Retrieves all reminder keys for the current date from AsyncStorage.

Input Parameter(s)
- None

Operation(s)
- Retrieves all keys from AsyncStorage using the getAllKeys function.
- Filters the keys based on the current date using moment().format('YYYY-MM-DD').
- Retrieves the data for the filtered keys using AsyncStorage.multiGet.
- Maps over the data and pushes the keys of the reminders that have a date equal to the current date and whose alarm type is not 'Meta' to todayData.


Artifact(s) Produced
- todayData (Array): An array of strings representing the keys of the reminders that have a date equal to the current date and whose alarm type is not 'Meta'.

Output Parameter(s)

- Returns an array of strings representing all the keys in AsyncStorage that have a date equal to the current date and whose alarm type is not 'Meta'. If there are no such keys, an empty array is returned.

```
[
  key1: string,
  key2: string,
  ...
]
```
Note: The output parameter is returned as a Promise since the AsyncStorage operation is asynchronous. If there is an error during the retrieval of keys, the function returns null.

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET getAllUpcoming**

Retrieves all reminder keys for future dates from AsyncStorage.


Input Parameter(s)
- None

Operation(s)
- Retrieves all keys from AsyncStorage using the getAllKeys function.
- Filters the keys based on whether the date in the key is after the current date using moment().format('YYYY-MM-DD').
- Retrieves the data for the filtered keys using AsyncStorage.multiGet.
- Maps over the data and pushes the keys of the reminders that have a date after the current date and whose alarm type is not 'Meta' to upcomingData.


Artifact(s) Produced
- upcomingData (Array): An array of strings representing the keys of the reminders that have a date after the current date and whose alarm type is not 'Meta'.

Output Parameter(s)

- Returns an array of strings representing all the keys in AsyncStorage that have a date after the current date and whose alarm type is not 'Meta'. If there are no such keys, an empty array is returned.

```
[
  key1: string,
  key2: string,
  ...
]
```

Note: The output parameter is returned as a Promise since the AsyncStorage operation is asynchronous. If there is an error during the retrieval of keys, the function returns null.

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET getAllMeta**

Retrieves all reminder keys for future dates from AsyncStorage.


Input Parameter(s)
- None

Operation(s)
- Fetches all keys from AsyncStorage using the getAllKeys() method
- Parses the value of each key using AsyncStorage.multiGet() to retrieve an array of key-value pairs
- Checks if the alarmType property of each parsed object is equal to 'Meta'
- Creates an array of keys with metadata objects (alarmType = 'Meta')


Artifact(s) Produced
```
{
  key: string,       // Unique identifier for the reminder
  datetime: string,  // Date and time of the reminder in ISO 8601 format
  title: string,     // Title of the reminder
  note: string,      // Additional note for the reminder
  alarmType: string  // Type of alarm (Meta, OneTime or Repeat)
}
```

Output Parameter(s)

- Returns an array of strings representing all the keys in AsyncStorage that have an alarm type of 'Meta'. If there are no such keys, an empty array is returned.

```
[
  key1: string,
  key2: string,
  ...
]
```

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **GET clearAll**

Clears all data from AsyncStorage and cancels all scheduled alarms using ReactNativeAN.


Input Parameter(s)
- None

Operation(s)
- Retrieves all scheduled alarms using the ReactNativeAN.getScheduledAlarms function and stores the result in allAlarmData.
- Iterates over all alarms in allAlarmData using the map function and cancels them using the ReactNativeAN.deleteAlarm function.
- Clears all data from AsyncStorage using the AsyncStorage.clear function.


Artifact(s) Produced
```
None
```

Output Parameter(s)

- None


Note: The function does not return anything, but it can throw an error during the clearing of data or the canceling of alarms.

---------------------------------------------------------------------------------------------------------------------------------------------------------
### **DELETE removeKey**

Removes a key-value pair from AsyncStorage.

Input Parameter(s)
- key (String): The key of the data to be removed from AsyncStorage.

Operation(s)
- Attempts to remove the data from AsyncStorage using the AsyncStorage.removeItem function.
- If the removal is successful, the function returns true. If there is an error, the function returns false.


Artifact(s) Produced
```
None
```

Output Parameter(s)

- Returns a boolean value indicating whether the removal of data was successful. Returns true if successful, false otherwise.



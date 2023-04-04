## Alarm


## Storage

**POST storeData**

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
**GET getData**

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
**GET getAllKeys**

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
**GET getAllToday**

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
**GET getAllUpcoming**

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
**GET getAllMeta**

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
**GET clearAll**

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
**DELETE removeKey**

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



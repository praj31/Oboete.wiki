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
  key: string
  datetime: string
  title: string
  note: string
  alarmType: string
}
```


Output Parameter(s)
```
{
  success: boolean
  key: string
}
```




Operation(s)

Retrieves the reminder object from AsyncStorage using the provided key

Artifact(s) Produced

none

Output Parameter(s)

If the key exists in AsyncStorage:

{
key: string
datetime: string
title: string
note: string
alarmType: string
}

If the key does not exist in AsyncStorage:

null

Note: The output parameter is returned as a Promise since the AsyncStorage operation is asynchronous.

**GET getData**

Input Parameter(s)
- key: string - key of the reminder object to retrieve

Operation(s)
- Adds a property key (uuid.v4)
- Augments key to be key + "_" + date

Artifact(s) Produced
```
{
  key: string
  datetime: string
  title: string
  note: string
  alarmType: string
}
```


Output Parameter(s)
```
{
  success: boolean
  key: string
}
```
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
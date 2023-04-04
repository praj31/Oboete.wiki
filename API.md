## Storage

POST storeData

Input Parameters
- value: Reminder

Operations
- Adds a property key (uuid.v4)
- Augments key to be key + "_" + date

Produced
```
{
  key: string
  datetime: string
  title: string
  note: string
  alarmType: string
}
```


Output Parameters
```
{
  success: boolean
  key: string
}
```
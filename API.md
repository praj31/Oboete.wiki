## Storage

### POST storeData

Input Parameters
- value: Reminder

Operations
- Adds a property key (uuid.v4)
- Augments key to be key + "_" + date

Output Parameters
- JSON { success: boolean, key }
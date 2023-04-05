## Greetings
### **Function Name: generateGreetings**
Input Parameters: 
- None

Output: 
- string

Function Description:

- This function generates a greeting based on the current time. It gets the current hour and returns a string representing the appropriate greeting for that time.

Artifacts Produced:

A string representing the greeting based on the current time. The possible values are:

- 'goodMorning': if the current time is between 3:00 AM and 11:59 AM
- 'goodAfternoon': if the current time is between 12:00 PM and 4:59 PM
- 'goodEvening': if the current time is between 5:00 PM and 9:59 PM
- 'goodNight': if the current time is between 10:00 PM and 2:59 AM
- 'hiThere': if the current time is not within the above ranges

Example Usage:
```
const greeting = generateGreetings();
console.log(greeting); // outputs "goodMorning" or "goodAfternoon" or "goodEvening" or "goodNight" or "hiThere"
```
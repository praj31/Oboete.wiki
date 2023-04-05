## Theme
### **Function Name: None**
Input Parameters: None
Output: An object representing a theme with color properties

Function Description:

This code exports an object called "theme" that contains color properties to be used in styling the application. The available color properties are:

primary: a shade of purple ('#7209b7')
white: pure white ('#fff')
black: a dark shade of gray ('#333')
gray: a light shade of gray ('#999')
border: a very light shade of gray ('#dcdcdc')
light: an even lighter shade of gray ('#f7f7f7')
warning: a shade of red for indicating warning or error states ('#d90202')
Artifacts Produced:

An object with the following properties:

color: an object containing the available color properties

---------------------------------------------------------------------------------------------------------------------------------------------------------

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
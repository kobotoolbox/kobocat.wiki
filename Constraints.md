In order to limit the digits of numbers in your survey you can use **regex()** function. This can only be done when the field type is **text** and the **appearance** field is specified as number so as to only show the numbers keypad on the Android device. 

For example, if you would like to limit the phone number to only 10 digits the constraint is **regex(.,'[0-9]{10}')**. The xlsform syntax is illustrated as follows:

| type | name | label | constraint  | appearance | 
| ------ | ------ | ------ | ------ | ------ |
|  text | phone_number | Phone number | regex(.,'[0-9]{10}') | numbers |
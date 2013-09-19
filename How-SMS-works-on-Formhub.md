
Formhub allows users with low end phones or those who don’t have access to mobile data network  to  access surveys. For one to use SMS for data collection an sms enabled form needs to be designed.

### How to create an sms enabled form

On the **survey worksheet**:

Create an additional column called sms_field on the survey worksheet as shown below:

| type | name | sms_field | label |
| ------ | ------ | ------ | ------ |
   * **sms_field**: is the part of the form that will be typed by users. 
   * The sms field should be short, a single a character can be used.

Questions on the survey should be within groups

| type | name | sms_field | label |
| ------ | ------ | ------ | ------ |
| begin group | section1 | a |  |
| integer | age |  | How old are you? |
| select one from yes_no | has_children |  | Do you have any children? |
| date | bday |    | What's your birth day? |
| text | name |    | What is your name?  |
| end group  |  |    |   |
| begin group | browsers | b |   |
| select all that apply from browsers | web_browsers |   | What web browsers do you use? |
| end group |  |    |  |

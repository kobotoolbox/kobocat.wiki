Calculations can be performed in your survey. This can be simply achieved by using calculate in the **type** column of your excel sheet.
The **${name_of_calculated_field}** expression is used to perform the specific calculation.
The calculation field is usually hidden in ODK Collect.

The syntax below shows how calculations can be done:

| type | name | label  | calculation |
| ------ | ------ | ------ | ------ |
| decimal | amount | What was the amount of the meal? |  |
| calculate | tip | (Label is not required because calculates do not display any content) | ${amount} * 0.18 |
| note | display |  18% tip for your meal is: ${tip} | |

The full Excel survey can be downloaded from [here](https://formhub.org/formhub_u/forms/tip_calculator).

 * +  Corresponds to add
 * - Corresponds to subtract
 * * Corresponds to multiply

For division is the word “div” is used, the syntax below shows how to calculate the percentage number of female Computer Science students in a University.

| type | name | label  | calculation |
| ------ | ------ | ------ | ------ |
| integer |  cs_students | Enter the total number of Computer Science students |  | 
| integer | female | Enter the number of female Computer Science students | |
| calculate | female_percentage | (Label is not required because calculates do not display any content.)| ${female}*100 div ${cs_students}|
| note | display | % of female Computer Science students is: ${female_percentage} |  |

If you would like the result to return the rounded value then your calculation for the above example will be as follows:
_round(${female}*100 div ${total_cs},0)_

For more details on the list of all the functions and operations used for various calculations, visit this [page](http://opendatakit.org/help/form-design/binding/).


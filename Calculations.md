
Calculations can be performed in your survey. This can be simply achieved by using calculate in the **type** column of your excel sheet.
The **${name_of_calculated_field}** expression is used to perform the specific calculation.
The calculation field is usually hidden in ODK Collect.

The syntax below shows how calculations can be done:

| type | name | label  | calculation |
| ------ | ------ | ------ | ------ |
| decimal | amount | What was the amount of the meal? |  |
| calculate | tip | (Label is not required because calculates do not display any content) | ${amount} * 0.18 |
| note | display |  18% tip for your meal is: ${tip} | |


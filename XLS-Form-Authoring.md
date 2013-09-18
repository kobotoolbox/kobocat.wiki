### New cascading selects

The new cascading select uses the **select_one** fields and has a **choice_filter** column

**Survey worksheet:**

| type | name | label | choice_filter | 
| ------ | ------ | -----  |------  |
|  select_one country | country | Country |     |
|  select_one country |  cities  | Cities | country=${country} |


**Choices worksheet:**

| list name | name | label | country |
| ------ | ------ | ------ | ------ |
| country | usa | Usa |        |
| country | france | France |        |
| country | southafrica | South Africa |    |
| country | southkorea | South Korea |      |
| cities | newyork | New York | usa |
| cities | losangeles | Los Angeles | usa |
| cities | paris | Paris | france |
| cities | nice | Nice | france |
| cities | capetown | Capetown | southafrica |
| cities | johannesburg | Johannesburg | southafrica |
| cities | seoul | Seoul | southkorea |
| cities | daegu | Daegu | southkorea |

See the new cascading select illustrated in this xls form [New Cascading Select](https://formhub.org/formhub_demo/forms/new_cascading_example)

### Multiple language support in cascades

The new form of cascading selects supports multiple languages. Create a label column for each of the languages on the survey and choices worksheets. The syntax for multiple languages in cascades is as follows: 

**Survey worksheet:**

| type | name | label::English | label::French | choice_filter |
| ------ | ------ | ------ | ------ | ------ | 
| select_one country | country | Country | Pays |  |
| select_one cities | cities | Cities | Villes | country=${country} |

**Choices worksheet:**

| list name | name | label::English | label::French | country |
| ------ | ------ | ------ | ------ | ------ |
| country | usa | Usa | États-Unis |  |
| country | france | France | France |  |
| country | southafrica | South Africa | Afrique du Sud |  |
| country | southkorea | South Korea | Corée du Sud |  |
| cities | newyork | New York | New York | usa |
| cities | losangeles | Los Angeles | Los Angeles | usa |
| cities | paris | Paris | Paris | france |
| cities | nice | Nice | Nice | france |
| cities | capetown | Capetown | Capetown | southafrica |
| cities | johannesburg | Johannesburg | Johannesburg | southafrica |
| cities | seoul | Seoul | Seoul | southkorea |
| cities | daegu | Daegu | Daegu | southkorea |

### How to include signatures in forms

Some forms may require signatures or validation by one or more actors. With ODK collect, it is possible to collect a digital signature presented directly on the screen of a Smartphone or of a tablet. 

The syntax to include signatures in form is as follows:

| type | name | label | appearance |
| ------ | ------ | ------ | ------ |
| image | signature | Signature | signature |

**Example of the capture of signature on an Android phone:**

For clear understanding on the capture of signature on an Android  phone, we will use the _consent_signature_ xls form.

**How to capture signature on an Android phone**

1. On ODK Collect main menu , select **Fill Blank Form**. You will be able to see a list of forms on your phone.
1. Click on __**consent_signatures**__
1. Tap the forward arrow button to proceed or swipe the screen (depending on your Navigation settings).
1. After reading the consent, click on the checkbox to continue.
1. To capture the signature click on **Gather Signature**, a blank screen will display as shown below.
1. Sign by tracing designs with your fingertips.
1. Then, click **Save** and **Close** if you are satisfied with the design, if you would like to redo the signature, click on the **Reset tab** and trace the design with your finger again.

### Constraints

In order to limit the digits of numbers in your survey you can use **regex()** function. This can only be done when the field type is **text** and the **appearance** field is specified as number so as to only show the numbers keypad on the Android device. 

For example, if you would like to limit the phone number to only 10 digits the constraint is **regex(.,'[0-9]{10}')**. The xlsform syntax is illustrated as follows:

| type | name | label | constraint  | appearance | 
| ------ | ------ | ------ | ------ | ------ |
|  text | phone_number | Phone number | regex(.,'[0-9]{10}') | numbers |


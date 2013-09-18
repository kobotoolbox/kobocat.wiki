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




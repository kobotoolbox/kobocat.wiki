### New cascading selects

The new cascading select uses the **select_one** fields and has a **choice_filter** column

### Survey worksheet:  

| type | name | label | choice_filter | 
| ------ | ------ | -----  |------  |
|  select_one country | country | Country |     |
|  select_one country |  cities  | Cities | country=${country} |


### Choices worksheet:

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
### New cascading selects

The new cascading select uses the **select_one** fields and has a **choice_filter** column

### Survey worksheet:  

| type | name | label | choice_filter | 
| ------ | ------ | -----  |------  |
|  select_one country | country | Country |     |
|  select_one country |  cities  | Cities | country=${country} |
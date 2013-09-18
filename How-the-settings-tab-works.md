### Sheets on the xlsform

When authoring xlsforms there various worksheets which include:

* survey
* choices
* settings 

### How the settings tab works.

The settings sheet is the third sheet on the xlsform. When authoring forms one can include the settings sheet. The form properties are the column headers on the settings sheet.
Column headers that are defined on the settings sheet include:

* form_title
* form_id
* public_key 
* submission_url
* default_language

See below the tabular notation of the settings tab on the xlsform:

| form_id | form_title | default_language |
| ------ | ------ | ------ |
| tutorial_xlsform | Tutorial XLSForm | english |

The syntax for the settings sheet on an xlsform is shown by the image below:
![](http://farm6.staticflickr.com/5524/9800880714_abc61d5b1d.jpg)

For **encrypted forms**, the settings tab has the following column headers:
* id_string
* public_key 
* submission url

See below the tabular notation of the settings sheet on an encrypted xlsform:

| id_string | submission url | public_key |
| ------ | ------ | ------ |
| transport_encrypted | https://formhub.org/formhub_demo/submission |  |

The syntax for the settings sheet on a form is shown by the image below:

![](http://farm6.staticflickr.com/5449/9236043481_4c5e58a22d.jpg)




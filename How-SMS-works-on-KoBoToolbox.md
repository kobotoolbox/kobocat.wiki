KoBoToolbox allows users with low end phones or those who don’t have access to mobile data network  to  access surveys. For one to use SMS for data collection an sms enabled form needs to be designed.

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

On **choices worksheet**:

1. Create a column named **sms_option**, represents the value that the user will type on the phone.

| list name | name | sms_option | label |
| ------ | ------ | ------ | ------ |
| browsers | firefox | ff | Mozilla Firefox  |
| browsers | chrome | gc | Google Chrome |
| browsers | ie | ie | Internet Explorer |
| browsers | safari | saf | Safari |

**Note:**

The sms option should be should be shorter than the value on the name columns.

For the **Settings** worksheet, have a look at the **Optional Settings** section on [SMS Support](https://formhub.org/syntax/#9-sms-support).

Upload the form to your KoBoToolbox account, two messages in green will be displayed as shown on the image below:

![](http://farm3.staticflickr.com/2871/9915195776_de3465038e_o.png)

#### How to setup an SMS gateway to send sms messages from KoBoToolbox

After uploading the SMS compatible form to KoBoToolbox:

* Double click on the form to go to the forms page.
* Scroll down to the **SMS Support** section.

![](http://farm8.staticflickr.com/7407/9915246054_87892fe592_o.png)

* Enable SMS Support by selecting yes on the dropdown list.

![](http://farm3.staticflickr.com/2864/9915344523_937bdca246_o.png)

* Confirm that **SMS Keyword** matches the one you had created on the **Settings** worksheet of your xls form.
* Click on **Save Changes**.
* Select the **SMS API**; you can select either use:
* The URL containing only your **username**
* The URL  that includes the form’s **id_string**

SMS APIs used by KoBoToolbox include:

* Telerivet
* Text it
* SMS sync
* Twilio
* Telerivet

#### Telerivet

1. Sign in to Telerivet.com and go to Service Page.
1. Follow instructions to add an application with either URL:
  * _https://formhub.org/formhub_demo/sms_submission/telerivet_ (URL containing only your username)
  * _https://formhub.org/formhub_demo/forms/sms_test_form/sms_submission/telerivet_ (URL  that includes the form’s id_string)
1. Then send an SMS KoBoToolbox submission to your Telerivet phone number to create a submission on KoBoToolbox.



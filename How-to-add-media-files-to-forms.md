#### Adding media files(image, audio and video)to forms

 Media files can be used as part of the survey questions. The file can either be an image,a video or an audio file. The media files are uploaded to formhub in the **Media section** of the form's page. The filenames are referenced from the xls form in a **media column**.

The xlsform syntax can be illustrated as follows:

**Survey worksheet:**

| type | name | label  | hint | audio |
| ------ | ------ | ------ | ------ | ------ | 
| select_one birds |  bird | What bird did you see? | Some birds have included images or audio. | question.wav  |

**Choices worksheet:**

| list name | name | label | image | 
| ------ | ------ | ------ | ------ |
| birds | eagle  | Eagle | eagle.png |
| birds | kingfisher | Kingfisher | kingfisher.png |
| birds | pigeon | Pigeon | pigeon.png | 

The full Excel survey can be downloaded from [https://formhub.org/formhub_u/forms/Birds](https://formhub.org/formhub_u/forms/Birds). See  the webform on formhub [here](https://birds.enketo.formhub.org/webform).
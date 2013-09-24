Two types of multiple choice questions can be authored using XLSForms. The **select_one** type creates a question with one possible answer, while the **select_multiple** type creates a question with more than one possible answer. 

#### Authoring questions using the select_one question type:

1. Add three columns in the **choices** sheet namely:
 * **list name** - contains the name of multiple choice list this choice belongs
 * **name** - holds the value that will be submitted to the database if this choice is selected.
 * **label** - is what will appear on the phone for this choice.

![](http://farm8.staticflickr.com/7320/9802855885_3397cbeca8_o.png)

1. Add a select one question to your survey, where the question type should be **select_one list_name**, **list name** must match a list from the choices worksheet.

On the **survey worksheet**:

![](http://farm4.staticflickr.com/3673/9802942673_0114167b9e_o.png)

On the **choices worksheet**:

![](http://farm8.staticflickr.com/7391/9802947203_3d0fef3ee5_o.png)

**Select_one** question type on an Android phone:

![](http://farm3.staticflickr.com/2833/9802870305_aaab629093_o.png)

#### Authoring questions using the select_multiple question type:

1. Apply step 1 as in select_one question
1. Add a select multiple question to your survey, where the question type should be **select_multiple list_name**,  **list name** must match a list from the choices worksheet.

![](http://farm8.staticflickr.com/7321/9802910606_d2b54f2404_o.png)

On the **choices** worksheet the syntax is as follows:

![](http://farm4.staticflickr.com/3787/9802928526_ebf7b0fb91_o.png)

**Select_multiple** question type on an Android phone:

![](http://farm4.staticflickr.com/3786/9802894585_c45888f446_o.png)

As shown in the above examples, **select_multiple** question appears with squares while the **select_one** question displays circles.
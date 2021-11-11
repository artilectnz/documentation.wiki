



# Introduction

The purpose of an action plan template is to simplify the workflow for users to create action plans. Configurators or admin users can pre-populate certain fields that are required to build an action plan, and the user can fill in the blanks. By doing so, the number of questions that are presented to the users can be reduced, thus enhancing user experience while providing a sense of ownership to the users.

All action plans created from the template will be associated to the `user_objective` episode of care. This special episode is created by the system when a new user record is created.


# Overview



1. On the Portal, go to the `Templates` tab, click `Add template`, and select `Action plan`.
![Templates](https://github.com/artilectnz/documentation/blob/main/image-20210326-021152.png)
2. Fill in the blanks accordingly.


## Pre-defined fields

![Pre-defined Fields](https://github.com/artilectnz/documentation/blob/main/image-20210125-222146.png)

Pre-defined fields are fields in an action plan that are configured by an admin or a configurator. When building an action plan, the system will combine these settings and the user-provided values to create an action plan.

Much of the fields here are similar to what you can experience in the patient dashboard. Some exception include `Duration` and `Target` values which will be answered by the users.


### **Days per week, Times per day**

These 2 fields are unique in the sense that if they are left unselected in the template builder, they will be converted into questions within User-defined fields. Likewise, if they are selected, the users wouldn’t see the relevant question(s) and the action plan builder will respect the selection made by the configurator.


## User-defined fields
![](https://github.com/artilectnz/documentation/blob/main/image-20210326-021316.png)

User-defined fields are questions that will be presented to the users in the form of a questionnaire. Practically, they behave exactly like any other questions, which means you can make modifications such as changing their response control type, or embedding Contentful entries.

However, because the value of these fields will be used to build an action plan, we need to impose certain restrictions. The details can be found in the walkthrough of each fields below.


### **Goal**

_Allowed answer types: string, category_

The action plan builder will create a new goal based on the response to this question. The action plan will then be linked to the newly created goal.


### **Duration**

_Allowed answer types: numeric, numeric-range_

This field captures the duration of the action plan.

The `Unit` field is **required** as its value will be rendered in the mobile app, and will be used by the system to calculate the end date of the action plan.


### **Target**

_Allowed answer types: numeric, numeric-range_

This field captures the target value of the action plan.

The `Unit` field is **recommended** as its value will be rendered in the mobile app which can provide a better user experience.


### **Days per week**

_Allowed answer type: category_

This fields captures the scheduled day(s) of the action plan.

Default options are Monday to Sunday.

Note: This question will be hidden if it is selected in the `Pre-defined fields`.

By modifying the `Maximum number of selection` field, you will be able to restrict the number of options the user can select. Default to 7.

For example, if you select 4, the user can select any number of options between 1 and 4 inclusive.

At the time of writing, the default options are hard-coded in the system. Any additional options will be ignored by the system.


### **Times per day**

_Allowed answer type: category_

This field captures the scheduled time(s) of the day of the action plan.

Default options are:



* Morning (0700)
* Lunch (1200)
* Afternoon (1500)
* Evening (1800)

Note: This question will be hidden if it is selected in the `Pre-defined fields`.

At the time of writing, the default options and their respective time are hard-coded in the system. Any additional options will be ignored by the system.

 

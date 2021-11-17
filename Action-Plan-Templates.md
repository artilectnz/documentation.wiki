# Introduction

The purpose of an action plan template is to simplify the workflow so that participants can create their own action plans. Configurators can pre-populate certain fields that are required to build an action plan, allowing the participant to fill in the blanks. By doing so, the number of questions that are presented to the participant can be reduced, thus enhancing user experience while providing a sense of ownership to participants.

All action plans created from the template will be associated to the `self-directed` episode of care. This special episode is created by the system when a participant creates their own action plans.


# How to build an Action Plan Template 

## Creating the template

<table>
  <tr>
   <td>

![Image 1](https://github.com/artilectnz/documentation/blob/main/image-20210326-021152.png)

   </td>
   <td>On the Portal, go to the <code>Templates</code> tab, click <code>Add template</code>, and select <code>Action plan</code>.
   </td>
  </tr>
</table>


## **Fill in the blanks accordingly**


<table>
  <tr>
   <td>

![Predefined fields](https://github.com/artilectnz/documentation/blob/main/image-20210125-222146.png)

   </td>
   <td><strong>Pre-defined fields </strong>
<p>
Pre-defined fields are fields in an action plan that are configured by an admin or a configurator. When building an action plan, the system will combine these settings and the user-provided values to create an action plan.
<p>
Much of the fields here are similar to what you can experience in the patient dashboard. Some exceptions include <code>Duration</code> and <code>Target</code> values which will be answered by the users.
<p>
<strong>Days per week, Times per day</strong>
<p>
These 2 fields are unique in the sense that if they are left unselected in the template builder, they will be converted into questions within User-defined fields. Likewise, if they are selected, the users wouldn’t see the relevant question(s) and the action plan builder will respect the selection made by the configurator.
   </td>
  </tr>
  <tr>
   <td>

![User Defined](https://github.com/artilectnz/documentation/blob/main/image-20210326-021316.png)

   </td>
   <td>User defined fields 
<p>
User-defined fields are questions that will be presented to the users in the form of a questionnaire. Practically, they behave exactly like any other questions, which means you can make modifications such as changing their response control type, or embedding Contentful entries.
<p>
However, because the value of these fields will be used to build an action plan, we need to impose certain restrictions. The details can be found in the walkthrough of each fields below.
<p>
<strong>Goal</strong>
<p>
<em>Allowed answer types: string, category</em>
<p>
The action plan builder will create a new goal based on the response to this question. The action plan will then be linked to the newly created goal.
<p>
<strong>Duration</strong>
<p>
<em>Allowed answer types: numeric, numeric-range</em>
<p>
This field captures the duration of the action plan.
<p>
The <code>Unit</code> field is required as its value will be rendered in the mobile app, and will be used by the system to calculate the end date of the action plan.
<p>
<strong>Target</strong>
<p>
<em>Allowed answer types: numeric, numeric-range</em>
<p>
This field captures the target value of the action plan.
<p>
The <code>Unit</code> field is recommended as its value will be rendered in the mobile app which can provide a better user experience.
<p>
<strong>Days per week</strong>
<p>
<em>Allowed answer type: category</em>
<p>
This fields captures the scheduled day(s) of the action plan.
<p>
Default options are Monday to Sunday.
<p>
Note: This question will be hidden if it is selected in the <code>Pre-defined fields</code>.
<p>
By modifying the <code>Maximum number of selection</code> field, you will be able to restrict the number of options the user can select. Default to 7.
<p>
For example, if you select 4, the user can select any number of options between 1 and 4 inclusive.
<p>
At the time of writing, the default options are hard-coded in the system. Any additional options will be ignored by the system. 
<p>
<strong>Times per day</strong>
<p>
<em>Allowed answer type: category</em>
<p>
This field captures the scheduled time(s) of the day of the action plan.
<p>
Default options are:
<ul>

<li>Morning (0700)

<li>Lunch (1200)

<li>Afternoon (1500)

<li>Evening (1800)

<p>
Note: This question will be hidden if it is selected in the <code>Pre-defined fields</code>.
<p>
At the time of writing, the default options and their respective time are hard-coded in the system. Any additional options will be ignored by the system.
</li>
</ul>
   </td>
  </tr>
</table>

 

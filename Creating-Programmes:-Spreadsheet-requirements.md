## **Filling in a spreadsheet**

Here is an example of a blank spreadsheet 'template'. 

![](https://github.com/artilectnz/documentation/blob/main/google%20sheet%20.png)

There are several columns to a spreadsheet. These remain the same for every programme built. Some of these fields have requirements and others do not. 

The fields that require content are:
* Intervention_plan_code (Column A)
* Prev_stage_id (Column B)
* Stage_id (Column E)
* Content text (Column G)
* Is_active (Column L) 

Dependent on the context of the piece of content being delivered the following columns may also be required: 
* External_reference (Column K)
* Condition (Column C)
* Time_delay (Column D) 

## **Requirements** 

<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20A.png)

   </td>
   <td><strong>Column A: intervention_plan_code</strong>
<p>
The intervention plan code is a <strong>mandatory</strong> field. This field should read the same for all rows inside of a spreadsheet. 
<p>
Requirements: 
<ul>

<li>Each row should have identical codes 

<li>There should be NO spacing between words 

<li>Words can be separated by either capital letters (PukekoHealth) or underscores (Pukeko_Health) 

<li>Codes can include numbers 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20B%201.png)

![](https://github.com/artilectnz/documentation/blob/main/Column%20B%202.png)

   </td>
   <td><strong>Column B: prev_stage_id </strong>
<p>
The previous stage ID refers to the ID of the message that will be delivered BEFORE. It is a <strong>mandatory</strong> field. 
<p>
There may be several  prev_stage_id’s for a single  message. If there is more than one previous stage ID required these should be separated by a comma and NO space bar (i.e. 30,40) 
<p>
Requirements: 
<ul>

<li>A previous stage ID should be from a row ABOVE the row currently being filled in. 

<li>Multiple stage ID’s should be separated by a comma ONLY.
 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20C.png)

   </td>
   <td><strong>Column C: condition</strong>
<p>
Conditions are in reference to any ‘responses offered’ from a previous stage ID. A condition prevents a user from receiving a message/content (continuing with their programme) until they have ‘agreed’ to this issue. 
<p>
Conditions enable people to present different messages/pieces of content to users dependent on their answers or preferences. 
<p>
There might be multiple conditions that deliver the same message. If this is the case then multiple responses should be separated by ‘or’ and space bar (i.e. Yes or No). 
<p>
When there are several conditions from multiple stage ID’s the conditions should be written in the order of previous stage ID. 
<p>
Requirements: 
<ul>

<li>If a previous stage ID offers a response this field is <strong>mandatory</strong> 

<li>If a previous stage ID does not offer a response this column should remain empty 

<li>Conditions should be enclosed inside of apostrophes 

<li>Conditions should begin with ‘$x=’ 

<li>If a word inside a condition includes an apostrophe (e.g. That’s) then it should be broken with \ (e.g. That\’s) 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20D.png)

   </td>
   <td><strong>Column D: time_delay </strong>
<p>
Time delays can be used to influence the length of a programme and how much content a user receives at one time. This is an optional field. 
<p>
For more information please see the time delay convention document. 
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20E.png)

   </td>
   <td><strong>Column E: stage_id</strong>
<p>
Stage ID’s determine how a programme is read. They generally read in numeric order and can include letters also (i.e. 10a). 
<p>
Requirements 
<ul>

<li>Row 1 should have the stage ID of 1

<li>A stage ID should be a single number (or combination of a number and letter(s)) 

<li>The FINAL stage ID should read 'EOM'. This signals the end of a programme. 

<p>
<em>Tip: we tend to go up in ‘10’s’ (i.e. 10,20,30…) so that if you want to edit/add in additional rows there are additional numbers to work with without having to add in several letters (this can become confusing)</em>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20F.png)

![](https://github.com/artilectnz/documentation/blob/main/Colum%20F%202.png)

   </td>
   <td><strong>Column F: responses_offerred </strong>
<p>
Responses are used to enable a participant to be actively engaged with their programme and to enable the content and/or messages they receive to be personalised to their needs and wants. 

As a coach responses offered can be used as a tool to driven certain messages to certain subgroups only. For instance you might ask a participant if they would like to learn more and offer the responses 'Yes' and 'No'. If a participant were to click 'Yes' then you would want them to receive the content but if they pressed 'No' then you would not. 

Responses offered related directly to the 'Conditions' of the following rows therefore, it is important that each response is then recognised as a condition also. 

Important Notes:
* All responses should be included as a subsequent 'condition' 
* Responses should be seperated by a comma and a space bar 
* You can include multiple response options 
* Responses could be a single word or a sentence 
* Responses should NOT include a comma in them (the intervention engine will read this as a seperate response)
</p>

   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20G.png)

   </td>
   <td><strong>Column G: content_text </strong>
<p>
The content text field is what is delivered to a user through their inbox. This is delivered similar to an SMS. This is a <strong>mandatory</strong> field.
<p>
Requirements: 
<ul>

<li>This field requires some form of content (note: if you are wanting to deliver content or an action plan in isolation then this field should be filled with a spacebar) 

<p>
Tip: when determining how many words to include in this field - or whether to break up the content - consider how long you would expect a text message to be. 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20H.png)

   </td>
   <td><strong>Column H: content_type </strong>
<p>
This field is optional and is filled in to define what type (or combination of) content is being delivered to a user. 
<p>
The general terms that might be used here are: 
<ol>

<li>Text 

<li>Template 

<li>Action plan 

<p>
Or any combination of the above. 
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Column’s I and J:</strong> <strong>content_type and content_URL</strong>
<p>
Both of these fields are not required. 
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20K.png)

   </td>
   <td><strong>Column K: external_reference </strong>
<p>
An external reference refers directly to any template, external link or action plan that you would like to deliver inside a programme. 
<p>
This ‘reference’ refers to the final combination of numbers and letters at the end of a URL (see example). 
<p>
This reference should be directly copy and pasted from the template/action plan/external reference you would like to deliver to a user. 
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Column%20L.png)

   </td>
   <td><strong>Column L: is_active </strong>
<p>
The column is <strong>mandatory</strong> for a row to be ‘activated’. For all rows this column should be filled in with a ‘1’. 
   </td>
  </tr>
</table>
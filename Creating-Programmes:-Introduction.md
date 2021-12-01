## **Overview**


<table>
  <tr>
   <td>

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.jpg). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/image1.jpg" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>Programs:
<ul>

<li>Enable participants to build their knowledge, skills and confidence in an area, over time. 

<li>Roll out over a time period (anywhere from days to months). 

<li>Are delivered both via the messaging interface, and with content directly to a users feed screen

<p>
Program components include:
<ul>

<li>Messages

<li>Responses to those messages

<li>Interactions, which support participants to: 
<ul>
 
<li>Build action plans (reminders, trackers)
 
<li>Engage in more in-depth content (templates)
</li> 
</ul>
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
</table>


Programs are configured in a spreadsheet - specifically a Google Sheet. 

There are a number of controls in the spreadsheet that manage how message based interventions are delivered. 

The key controls are:



* Program Name
* Stage ID (think of this as a line number in a program)
* Previous Stage ID (i.e. what comes before the current line. Sometimes there could be numerous lines)
* The content text (i.e. the words that appear in the message interface)
* Responses offered (i.e. answer options)
* Conditions (i.e. where we can make a logical comparison)
* 

<table>
  <tr>
   <td>
Control
   </td>
   <td>Column
   </td>
   <td colspan="2" >Description
   </td>
  </tr>
  <tr>
   <td>Program Name
   </td>
   <td>A
   </td>
   <td colspan="2" >This is the name of your program
<p>
Titled: Intervention_Plan Code
   </td>
  </tr>
  <tr>
   <td>Content Text
   </td>
   <td>G
   </td>
   <td>

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/image2.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>The words that are presented to the participant in each message 
   </td>
  </tr>
  <tr>
   <td>Responses offered
   </td>
   <td>F
   </td>
   <td>

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/image3.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>These are answers that the participant can use to reply to messages
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>C
   </td>
   <td colspan="2" >This is how as a program designer you can configure logical comparisons on answers offered by participants, thereby branching message content based on replies. 
<p>
The syntax for expressing Conditions is: $X=’Yes please’ or $X=’Can I start a bit later?’. 
   </td>
  </tr>
  <tr>
   <td>Stage_ID
   </td>
   <td>E
   </td>
   <td colspan="2" >This is the line number for each message
   </td>
  </tr>
  <tr>
   <td>Prev_Stage_ID
   </td>
   <td>B
   </td>
   <td colspan="2" >This(these) is/are the line number(s) for messages that come beforehand
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/image4.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>So let’s look at this example...

![](https://github.com/artilectnz/documentation/blob/main/Example_Program_Table.JPG)

   </td>
  </tr>
</table>


Conditions are used to create branching logic. And the Stage_IDs, and previous_stage_IDs are the means for managing branched content. 




<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Content_Template_Message.jpg)

   </td>
   <td>Messages can be used to introduce content, or behaviour change techniques (like creating action plans), or ‘workouts’. 
<p>
These include
<ul>

<li>Adding in Templates (Surveys, Content, Questionnaires) to accompany a message

<li>Adding in Action Plans (helping participants to set up Goals, Trackers, or their own Action Plans) 

<li>Adding in External Content links (YouTube, Spotify, Web)
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td colspan="2" >If we extend the example above, two additional columns come into play in order to introduce more complex message based interactions: Content_Type and External_Reference

![](https://github.com/artilectnz/documentation/blob/main/Example_Program_Table_w_Template.JPG)

There are three different Content Types:

* Text
* Text and Template
* Text and Action Plan

The external reference is a pointer to the Template that will be invoked by the message.

Full instructions can be found [here](https://github.com/artilectnz/documentation/wiki/Creating-Programmes:-Adding-in-action-plans,-templates-and-external-references).

   </td>
  </tr>
</table>


A detail specification and requirements of columns can be found [here](https://github.com/artilectnz/documentation/wiki/Creating-Programmes:-Spreadsheet-requirements)

The spreadsheet template is standard for all programmes - with several components to consider. The basic template is outlined below.  

![](https://github.com/artilectnz/documentation/blob/main/Screen%20Shot%202021-12-01%20at%203.14.39%20PM.png)
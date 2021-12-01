## **Overview**


<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Programme%20example%201.png)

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


**Programs are configured in a spreadsheet - specifically a Google Sheet.**

Here is an example of what a spreadsheet template looks like. 

![](https://github.com/artilectnz/documentation/blob/main/google%20sheet%20.png)

## **Controlling a spreadsheet**

There are a number of controls in the spreadsheet that manage how message based interventions are delivered. 

The key controls are:
* Program Name (intervention code)
* Stage ID (think of this as a line number in a program)
* Previous Stage ID (i.e. what comes before the current line. Sometimes there could be numerous lines)
* The content text (i.e. the words that appear in the message interface)
* Responses offered (i.e. answer options)
* Conditions (i.e. where we can make a logical comparison

<table>
  <tr>
   <td>
Control
   </td>
   <td>Column
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td>Program Name
   </td>
   <td>A
   </td>
   <td>This is the name of your program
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

![](https://github.com/artilectnz/documentation/blob/main/Content%20text.png)

<p>
The words that are presented to the participant in each message 
   </td>
  </tr>
  <tr>
   <td>Responses offered
   </td>
   <td>F
   </td>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Responses%20offered.png)

<p>
These are answers that the participant can use to reply to messages
   </td>
  </tr>
  <tr>
   <td>Condition
   </td>
   <td>C
   </td>
   <td>This is how as a programme designer you can configure logical comparisons on answers offered by participants, thereby branching message content based on replies. 
<p>
The syntax for expressing Conditions is: $X=’Yes please’ or $X=’Can I start a bit later?’. 
   </td>
  </tr>
  <tr>
   <td>Stage_ID
   </td>
   <td>E
   </td>
   <td>This is the line number for each message
   </td>
  </tr>
  <tr>
   <td>Prev_Stage_ID
   </td>
   <td>B
   </td>
   <td>This(these) is/are the line number(s) for messages that come beforehand
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/programme%20example%202.png)

   </td>
   <td>So let’s look at this example

<table>
  <tr>
   <td><strong>A</strong>
   </td>
   <td><strong>B</strong>
   </td>
   <td><strong>C</strong>
   </td>
   <td><strong>E</strong>
   </td>
   <td><strong>F</strong>
   </td>
   <td><strong>G</strong>
   </td>
  </tr>
  <tr>
   <td>Demo
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>1
   </td>
   <td>
   </td>
   <td>Hi there and welcome to MoodFit! Your six week mood management….
   </td>
  </tr>
  <tr>
   <td>Demo
   </td>
   <td>1
   </td>
   <td>
   </td>
   <td>10
   </td>
   <td>Yes please, Can I start a bit later?
   </td>
   <td>To get started we thought we’d start with ‘why am i feeling down? Are you ready to get started?
   </td>
  </tr>
  <tr>
   <td>Demo
   </td>
   <td>10
   </td>
   <td>$x=’Yes please’
   </td>
   <td>20
   </td>
   <td>
   </td>
   <td>Great
   </td>
  </tr>
  <tr>
   <td>Demo
   </td>
   <td>10
   </td>
   <td>$x=’Can I start a bit later?’
   </td>
   <td>30
   </td>
   <td>
   </td>
   <td>No worries - we will be back in touch tomorrow
   </td>
  </tr>
</table>


   </td>
  </tr>
</table>


Conditions are used to create branching logic. And the Stage_IDs, and previous_stage_IDs are the means for managing branched content. 

The actual Program Google Sheet has additional columns to manage more complexity, specifically to allow for:



* Adding in Templates (Surveys, Content, Questionnaires) to accompany a message
* Adding in Action Plans (helping participants to set up Goals, Trackers, or their own Action Plans) 
* Adding in External Content links (YouTube, Spotify, Web)

A detail specification and requirements of columns can be found [here](https://github.com/artilectnz/documentation/wiki/Creating-Programmes:-Spreadsheet-requirements): 

The spreadsheet template is standard for all programmes - with several components to consider. The basic template is outlined below. 

![](https://github.com/artilectnz/documentation/blob/main/Screen%20Shot%202021-12-01%20at%203.14.39%20PM.png)
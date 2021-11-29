## Time delays

<table>
  <tr>
   <td colspan="2" ><strong>Overview </strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >In a programme there is a time delay convention that can be used to control when a message is sent to (/received by) a user. This convention prevents messages from being sent as a single stream.
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="2" ><strong>Purpose  </strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >This document has the purpose of outlining how this convention works and its requirements.
<p>
A time delay might be added to control the length of delivery of a programme and to control the amount of content a user is receiving at a time. It may also be used to control how quickly messages are delivered and to allow a user to read the first message (or content) before receiving another. 
   </td>
  </tr>
</table>


## **The Convention**


<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/timing%20convention%201.png)

   </td>
   <td>Within a spreadsheet row D allows for a ‘time delay’ convention to be added. 
<p>
This convention acts to determine the timing that messages, templates or action plans are sent to a programme subscriber. 
   </td>
  </tr>
  <tr>
   <td><strong>Successful abbreviations:</strong> 
<p>
1. Seconds = s
<p>
2. Minutes = m
<p>
3. Hours = h 
<p>
4. Days = d
<p>
5. Seconds + minutes = ms (e.g. 1m30s)
<p>
6. Hours + minutes = hm (e.g. 1h20m)
<p>
7. Days + hours: dh (e.g. (2d6h)
   </td>
   <td>Time delays can be measured in minutes, seconds, hours, days or any combination of the following. 
<p>
<em>Note: all abbreviations should be written in LOWER CASE only. </em>
<p>
<em>Note: a combination of days and minutes or days and hours or minutes and seconds (and so on) should NOT contain any space bars </em>
   </td>
  </tr>
</table>


## **How timing works**


<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/time%20delay%201%20.png)

   </td>
   <td>A time delay is applied in relation to when the message (or template or action plan) from the ‘previous stage ID’ (column B) has been sent. 
<p>
Note: This means time delays are NOT in relation to when a user starts (or is prescribed their programme) 
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Screen%20Shot%202021-11-29%20at%204.47.01%20PM.png)

   </td>
   <td><strong>Sending several messages across several days </strong>
<p>
If you want to schedule 7 messages across 7 days each new row would read ‘1d’ as its time delay (Column D)
   </td>
  </tr>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Timing%20convention%20hours.png)

   </td>
   <td><strong>Sending a message the next day after sending multiple messages in a single day. </strong>
<p>
If you send multiple messages in a single day and then want the next message to be scheduled one day after the first message (e.g. 9am on Monday and then 9am on Tuesday) then you will need to schedule the timing in terms of HOURS after the last message (please see example). 
   </td>
  </tr>
</table>


## **Example**

<table>
  <tr>
   <td rowspan="3" >

![](https://github.com/artilectnz/documentation/blob/main/Screen%20Shot%202021-10-11%20at%2011.44.20%20AM.png)

   </td>
   <td>Message 2 (stage ID 10) would be received 30 seconds after message 1 has been sent
   </td>
  </tr>
  <tr>
   <td>Message 3 (stage ID 20) will be received 1 minute after Message 2 (stage ID 10)
   </td>
  </tr>
  <tr>
   <td>Message 4 (stage ID 30) will be received 1 minute and 20 seconds after Message 3 (stage ID 20)
   </td>
  </tr>
</table>
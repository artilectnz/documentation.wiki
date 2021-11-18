## **There are 3 major parts to integrating Contentful into survey templates:**

1. Create entries on Contentful.
2. Create survey templates.
3. Link Contentful entries to survey pages.

## **Create a Contentful entry**


<table>
  <tr>
   <td>
   </td>
   <td>For guide on how to create contents on Contentful, read<a href="https://github.com/artilectnz/documentation/wiki/Creating-Content-in-Contentful"> here</a>. 
   </td>
  </tr>
</table>


## **Create a survey template** 


<table>
  <tr>
   <td>

![Integration1](https://github.com/artilectnz/documentation/blob/main/Integrating%20contentful%201%20.png)

   </td>
   <td>On the Portal, go to the <code>Templates</code> tab, click <code>Add template</code>, and select <code>Survey</code>.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Draft the survey accordingly.
   </td>
  </tr>
</table>


## **Link contentful entry to survey pages** 

You can link only one Contentful entry to either `Content` or `Question + Content` pages.


<table>
  <tr>
   <td>
   </td>
   <td>Before linking, you will need the Contentful ID of the entry you want to link. In Contentful, note the URL of the entry. For example:
<ol>

<li><code>1https://app.contentful.com/spaces/88m42iqrrdet/entries/1dTWoN6oO25ST2ENHnvykY</code>
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>The Contentful ID is the string after <code>/entries/</code>. In the example above, it’s <code>1dTWoN6oO25ST2ENHnvykY</code>.
   </td>
  </tr>
  <tr>
   <td>

![Integration 2](https://github.com/artilectnz/documentation/blob/main/Integrating%20contentful%202.png)

   </td>
   <td>Once you enter a valid Contentful ID, its content, title, and description will be loaded into the survey builder.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>If you wish to display only the Contentful entry, select the <code>Content</code> option. Otherwise, <code>Question + Content</code> will display both the question and the Contentful entry.
   </td>
  </tr>
  <tr>
   <td>

![Integration 3](https://github.com/artilectnz/documentation/blob/main/Integrating%20contentful%203.png)

   </td>
   <td>By default, the Contentful entry will be rendered below the question (if <code>Question + Content</code> option is selected). You can override this behaviour by changing the Display position.
   </td>
  </tr>
  <tr>
   <td>

![Integration 4](https://github.com/artilectnz/documentation/blob/main/Integrating%20contentful%204.png)

   </td>
   <td>Example of the “content-first” configuration.
   </td>
  </tr>
  <tr>
   <td>

![Integration 5](https://github.com/artilectnz/documentation/blob/main/Integrating%20contentful%205.png)

   </td>
   <td>By default, the question response options will always be rendered as the last element. This behaviour cannot be overridden at the time of writing.
   </td>
  </tr>
</table>

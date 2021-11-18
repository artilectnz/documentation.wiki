## **Importing media to contentful**

For a walkthrough on how to work with Contentful media files. check[ here](https://www.contentful.com/help/working-with-media/).

**To import Contentful media files into the content template:**

<table>
  <tr>
   <td>

![Insert media](https://github.com/artilectnz/documentation/blob/main/Adding%20content%20in%20contentful.png)

   </td>
   <td>Click <code>Insert media</code> and select an option to link media file.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Once the file is linked, you should see the URL populated in the Markdown editor. The generated code might look something like this:
<p>
<code>1![FILE_NAME](CONTENTFUL_MEDIA_URL)</code>
<p>
<code>2</code>
<p>
<code>3For example:</code>
<p>
<code>4![Health Flatline ](//images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e</code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Grab the Contentful media URL.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><code>1//images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e2eb5/Health__Flatline__1_.png</code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Add <code>https:</code> to the Contentful media URL.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><code>1https://images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e2eb5/Health__Flatline__1_.png</code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>You can now use the URL in step 4 as the <code>src</code> field of our custom tags.
   </td>
  </tr>
</table>


You can find a 'cheat sheet' including our Contentful custom tags [here](https://github.com/artilectnz/documentation/wiki/Contentful-'Cheat-Sheet')
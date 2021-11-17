## **Create content**


<table>
  <tr>
   <td>

![](https://github.com/artilectnz/documentation/blob/main/Add%20rich%20content.png)

   </td>
   <td>To create rich contents that can be rendered in the mobile app, we need to create a Content Entry with the <code>Rich content</code> Content Model.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Fields</strong>
<p>
<code>Title</code> The title of the template. This will be rendered as the “questionnaire title” in the mobile app.
<p>
<code>Description</code> <em>(Optional)</em> The description of the template. This is for your convenience and will not be rendered in the mobile app.
<p>
<code>Content</code> <em>(Markdown)</em> This is where you define the look of the template using Markdown language.
   </td>
  </tr>
  <tr>
   <td>

![Markdown1](https://github.com/artilectnz/documentation/blob/main/Markdown%201.png)
![Markdown2](https://github.com/artilectnz/documentation/blob/main/Markdown%202.png)
   </td>
   <td><strong>Markdown</strong>
<p>
Contentful provides a convenient Markdown cheatsheet for your reference.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Custom tags</strong>
<p>
In addition to the Markdown syntax, we support additional tags that are designed to render multimedia content on the mobile app.
   </td>
  </tr>
</table>


### **Custom tags: Image**


<table>
  <tr>
   <td>
   </td>
   <td>The <code>img</code> tag renders the given image with an optional caption.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Syntax</strong>
<p>
<code>1&lt;img src="{IMAGE_URL}" label="{LABEL_TEXT}" /></code>
   </td>
  </tr>
  <tr>
   <td>

![Example](https://github.com/artilectnz/documentation/blob/main/Image%20-%20Contenful.png)

   </td>
   <td><strong>Example</strong>
<p>
<code>1&lt;img src="https://images.ctfassets.net/88m42iqrrdet/13b8wlCxaHuqtti0ljUIT1/f5b4403eebed31d64983f33f038205ea/tomasz-wozniak-V62UrdknDCA-unsplash.jpg" label="Running" /></code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Fields</strong>
<p>
<code>src</code> The URL of the image.
<p>
<code>label</code> <em>(Optional)</em> The caption of the image. This will be rendered below the image
   </td>
  </tr>
</table>


### **Custom tags: Audio**


<table>
  <tr>
   <td>
   </td>
   <td>The <code>audio</code> tags renders a card that contains the audio player with an optional caption on the top-center of the card.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Syntax</strong>
<p>
<code>1&lt;audio src="{AUDIO_ASSET_URL}" label="{LABEL_TEXT}" /></code>
   </td>
  </tr>
  <tr>
   <td>

![Example](https://github.com/artilectnz/documentation/blob/main/Audio%20example%20-%20Contentful.png)

   </td>
   <td><strong>Example</strong>
<p>
<code>1&lt;audio src="https://assets.ctfassets.net/88m42iqrrdet/4dSY6CrNl13IQgU4P3PcyL/8e7550cea956ce0c8dc588fe23db3fe7/rainforest-ambient.mp3" label="Forest ambient" /></code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Fields</strong>
<p>
<code>src</code> The URL of the audio asset.
<p>
<code>label</code> <em>(Optional)</em> The caption of the audio asset. This will be rendered in the top-center of the card.
   </td>
  </tr>
</table>


### **Custom tags: Video**


<table>
  <tr>
   <td>
   </td>
   <td>The <code>video</code> tag renders a card that contains a video player with an optional caption below the video.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Syntax
<p>
<code>1&lt;video src="{VIDEO_ASSET_URL}" label="{LABEL_TEXT}" /></code>
   </td>
  </tr>
  <tr>
   <td>

![Example](https://github.com/artilectnz/documentation/blob/main/Video%20example%20-%20contentful.png)

   </td>
   <td>Example
<p>
<code>1&lt;video src="https://videos.ctfassets.net/88m42iqrrdet/5ROjMb7w5hjuSaFLcJdCsF/01c61b3b9779b7f119605986a9557f10/butterfly.mp4" label="butterfly" /></code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Fields
<p>
<code>src</code> The URL of the video asset.
<p>
<code>label</code> <em>(Optional)</em> The caption of the video asset. This will be rendered below the video.
   </td>
  </tr>
</table>


### **Custom tags: PDF**


<table>
  <tr>
   <td>
   </td>
   <td>The <code>pdf</code> tag renders a card that contains a button that links to the given <code>DOCUMENT_URL</code>.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Syntax</strong>
<p>
<code>1&lt;pdf src="{DOCUMENT_URL}" label="{LABEL_TEXT}" /></code>
   </td>
  </tr>
  <tr>
   <td>

![Example](https://github.com/artilectnz/documentation/blob/main/PDF%20example%20-%20contentful.png)

   </td>
   <td><strong>Example</strong>
<p>
<code>1&lt;pdf src="https://assets.ctfassets.net/88m42iqrrdet/2uqJQvbfq7BKpsaHOtIyKO/2a96875cfc55f5f4daaef4bddf252f2f/sample.pdf" label="Sample document" /></code>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Fields</strong>
<p>
<code>src</code> The URL of the PDF document.
<p>
<code>label</code> _(Optional) _The caption of the PDF document. This will be rendered in the top-center of the card. Default to <code>"Attachment"</code>.
   </td>
  </tr>
</table>


### **Custom tags: Padding**


<table>
  <tr>
   <td>
   </td>
   <td>The <code>padding</code> tag renders a blank space of the given <code>value</code> in pixel. This is useful to create additional spacing that conventional Markdown syntax cannot achieve.
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Syntax</strong>
<p>
<strong><code>1&lt;padding value="{SPACING_VALUE}" /></code></strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Example</strong>
<p>
<strong><code>1&lt;padding value="30" /></code></strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Fields</strong>
<p>
<code>value</code> <em>(Number)</em> The number of pixels to render.
   </td>
  </tr>
</table>
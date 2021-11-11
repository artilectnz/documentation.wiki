# Templates, Surveys & Programme Management Guide 

### Overview 
This guide has been created to include all the requirements to build a programme. This guide will cover how to build templates, set up action plans, produce rich content in contentful (including imagery, video and audio), create a spreadsheet (programme), integrate templates and action plans into a spreadsheet (programme) as well as how to upload and update a programme. 

### Building a template 

Templates are used to deliver content outside of an inbox message to a user. This content is delivered within the app but within its own screen. Each template could be one - or several - pages long. Templates can deliver questionnaires (with multiple methods of response including numerically, as text and through categorisation) or rich content from contentful (including images, video and audio). Templates make content "beautiful" away from chat. 

The delivery of content is demonstrated through the images below.


Here you can see how both rich text (inclusive of bolding) and a question can be delivered through a template. This is the user experience. Templates are built to optimise the user experience.

All templates appear to a user through both chat and on their 'Home' screen. 

**How can you build a template?** 

1. On the portal go to the `Templates` tab, click `Add template`, and select `Survey`

2. Fill in the `Title` and `Button label` blanks

3. Click the `+` button next to ‘Pages’ to create a question and use the downward arrow to `Choose between question, content or question + content`.

* `Question`: This is used when you want to ask a question
* `Content`: This is used when you want to insert a form of content uploaded from contentful. This is used for rich text, audio, video, image, pdf. etc.
* `Question + content`: This is used if you want to deliver both content and ask a question - either before or after the content - i.e. if you wanted to show a video and pose a question on the same page.

Note: each page is a different screen but you can have as many “pages” per template as you want. To add another page you just click the '+' button again.

4. Once you have added all pages click `Create` to save the template

Note: keep each template to a single (or part of) a topic. Each template should only contain the amount of content that you want to be delivered/accessible at a single point in time.

5. Once you have created your template you will be able to access it under the `Templates` tab.

All templates you create will be found under this tab. You will have access to the full list of these (in alphabetical order).

**Adding more templates**

To add more templates you just need to repeat the steps above.

**Using templates**

Templates are used to store all content and are formatted in a spreadsheet to deliver programs and interventions. To learn how to load templates into a specific program see the “Building a Program” document.

**Viewing templates**

When you view a template you can see contents in a collapsed view or expand to see a preview.

**Collapsed view**

In the collapsed view you can see

* How many 'pages' are in the template
* What type of content each page is (i.e. a question indicates the page includes a question whereas a page indicates content)
* The title or question that sits inside the 'page'

**Expanded view**

You can also 'expand' content by clicking `Expand all` in the right corner. By clicking this you will be able to see a preview of what is embedded in each page.

* If content has been linked from `Contentful` then you will see a preview of this
* If there is a question you will be able to see this question.

This is an example of what expanded content looks like

This is an example of what an expanded question looks like

Note: to minimise content you just need to uncheck `Expand all`.

You can also preview individual pages by individually clicking on the `Double arrows` in the right hand corner of each page.

### Producing rich content in Contentful

There are 3 major parts to integrating Contentful into survey templates:

1. Create entries on Contentful.
2. Create survey templates.
3. Link Contentful entries to survey pages.


**Creating a Contentful entry**

**Create content**

To create rich contents that can be rendered in the mobile app, we need to create a Content Entry with the `Rich content` Content Model.

**Fields**

`Title` The title of the template. This will be rendered as the “questionnaire title” in the mobile app.

`Description` _(Optional)_ The description of the template. This is for your convenience and will not be rendered in the mobile app.

`Content` _(Markdown)_ This is where you define the look of the template using Markdown language.


**Markdown**

Contentful provides a convenient Markdown cheatsheet for your reference.


**Custom tags**

In addition to the Markdown syntax, we support additional tags that are designed to render multimedia content on the mobile app.


**Image**

The `img` tag renders the given image with an optional caption.


**Syntax**

```
1<img src="{IMAGE_URL}" label="{LABEL_TEXT}" />
```

**Example**

```
1<img src="https://images.ctfassets.net/88m42iqrrdet/13b8wlCxaHuqtti0ljUIT1/f5b4403eebed31d64983f33f038205ea/tomasz-wozniak-V62UrdknDCA-unsplash.jpg" label="Running" />
```

**Fields**

`src` The URL of the image.

`label` _(Optional)_ The caption of the image. This will be rendered below the image.

**Audio**

The `audio` tags renders a card that contains the audio player with an optional caption on the top-center of the card.

**Syntax**

```
1<audio src="{AUDIO_ASSET_URL}" label="{LABEL_TEXT}" />
```

**Example**

```
1<audio src="https://assets.ctfassets.net/88m42iqrrdet/4dSY6CrNl13IQgU4P3PcyL/8e7550cea956ce0c8dc588fe23db3fe7/rainforest-ambient.mp3" label="Forest ambient" />
```

**Fields**

`src`  The URL of the audio asset.

`label` _(Optional)_ The caption of the audio asset. This will be rendered in the top-center of the card.

**Video**

The `video` tag renders a card that contains a video player with an optional caption below the video.

**Syntax**

```
1<video src="{VIDEO_ASSET_URL}" label="{LABEL_TEXT}" />
```

**Example**

```
1<video src="https://videos.ctfassets.net/88m42iqrrdet/5ROjMb7w5hjuSaFLcJdCsF/01c61b3b9779b7f119605986a9557f10/butterfly.mp4" label="butterfly" />
```

**Fields**

`src`  The URL of the video asset.

`label` _(Optional)_ The caption of the video asset. This will be rendered below the video.

**PDF**

The `pdf` tag renders a card that contains a button that links to the given `DOCUMENT_URL`.

**Syntax**

```
1<pdf src="{DOCUMENT_URL}" label="{LABEL_TEXT}" />
```

**Example**

```
1<pdf src="https://assets.ctfassets.net/88m42iqrrdet/2uqJQvbfq7BKpsaHOtIyKO/2a96875cfc55f5f4daaef4bddf252f2f/sample.pdf" label="Sample document" />
```

**Fields**

`src`  The URL of the PDF document.

`label` _(Optional) _The caption of the PDF document. This will be rendered in the top-center of the card. Default to `"Attachment"`.

**Padding**

The `padding` tag renders a blank space of the given `value` in pixel. This is useful to create additional spacing that conventional Markdown syntax cannot achieve.

**Syntax**

```
1<padding value="{SPACING_VALUE}" />
```

**Example**

```
1<padding value="30" />
```

**Fields**

`value`  _(Number)_ The number of pixels to render.

**Import media from Contentful**

For a walkthrough on how to work with Contentful media files. check[ here](https://www.contentful.com/help/working-with-media/).

To import Contentful media files into the content template:

1. Click `Insert media` and select an option to link media file.
2. Once the file is linked, you should see the URL populated in the Markdown editor. The generated code might look something like this:

```
1![FILE_NAME](CONTENTFUL_MEDIA_URL)
2
3For example:
4![Health Flatline ](//images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e2eb5/Health__Flatline__1_.png)

```

3. 
4. Grab the Contentful media URL.
5. `1//images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e2eb5/Health__Flatline__1_.png`
6. Add `https:` to the Contentful media URL.
7. `1https://images.ctfassets.net/88m42iqrrdet/1S8Q9K84X1dUyKBPvJVFta/32bab50b134674879f70be97087e2eb5/Health__Flatline__1_.png`
8. You can now use the URL in step 4 as the `src` field of our custom tags.

You can find a 'cheat sheet' including Contentful content requirements [here](https://github.com/artilectnz/documentation/wiki/Contentful-'Cheat-Sheet')

**Create a survey template**

1. On the Portal, go to the `Templates` tab, click `Add template`, and select `Survey`.
2. Draft the survey accordingly.

**Link Contentful entry to a survey page**

You can link only one Contentful entry to either `Content` or `Question + Content` pages.

1. Before linking, you will need the Contentful ID of the entry you want to link. In Contentful, note the URL of the entry. For example:
2. `1https://app.contentful.com/spaces/88m42iqrrdet/entries/1dTWoN6oO25ST2ENHnvykY`
3. The Contentful ID is the string after `/entries/`. In the example above, it’s `1dTWoN6oO25ST2ENHnvykY`.
4. Once you enter a valid Contentful ID, its content, title, and description will be loaded into the survey builder.
5. If you wish to display only the Contentful entry, select the `Content` option. Otherwise, `Question + Content` will display both the question and the Contentful entry.
6. By default, the Contentful entry will be rendered below the question (if `Question + Content` option is selected). You can override this behaviour by changing the Display position.
7. Example of the “content-first” configuration.
8. By default, the question response options will always be rendered as the last element. This behaviour cannot be overridden at the time of writing.  


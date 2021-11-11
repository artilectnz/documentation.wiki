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


**Create a Contentful entry**

For guide on how to create contents on Contentful, read[ here](https://artilect.atlassian.net/wiki/spaces/PUK/pages/779583489).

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

You can find a 'cheat sheet' including Contentful content requirements [here](https://github.com/artilectnz/documentation/wiki/Contentful-'Cheat-Sheet') 


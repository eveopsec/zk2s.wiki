# Templates in zk2s

To format the text of posts to Slack, zk2s parses a template file containing multiple template definitions within.

### What it CAN do:

 - Provide a great degree of customization to your slack bot.
 - Use Markdown in formatting text.
 - Taunt your members in Slack for being bad at Eve.
 - Display any data from a killmail that you wish.

### What it can NOT do:
 - Allow any non-text media be inserted in the post.
 - Extend the use of the Slack API - you have to edit zk2s source code to improve that.
 - Embed links or media


### Before Execution

Before your template for Slack is executed but after it is determined to be within the defined filters, zk2s gathers some extra data on the kill that is passed to the template (in addition to the actual killmail data) to make deriving context for the kill slightly easier when writing a template. These data points include who got final blow, who was involved in the kill, etc. Further details on the actual structure of the data passed can be found further down.

### On Execution

Templates are executed fairly simply. The template name and bot the kill and extra data are passed to a language built-in package (`text/template`) along with a destination type `bytes.Buffer`. Assuming this did not fail, the resulting data is then stuffed in to the appropriate place of the Slack message, and sent on its way.

**When designing your template, it's important to remember a few things:**
 - Both the title and the body are handled as plain text.
 - Attempting to insert JSON or really anything else will not be met with favorable results.
 - Markdown links within text won't work (at least to my knowledge).
 - Title URL and coloring is handled by the application at this time.

### Data Structures Passed

TODO

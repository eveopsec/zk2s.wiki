# Customizing

To determine how a kill posted to Slack looks, zk2s executes the templates defined in `response.tmpl`. If you want to change how the posts are formatted and what information is posted, this is what you want to edit.

When templates are executed, the `data` struct defined in `slack.go` is passed as a pipeline. This makes the following accessible from within the template at this time of writing:
- `Killmail` CREST object (see below)
- `TotalValue` value of the kill as a formatted string
- `IsLoss` bool value representing if the kill is a loss or not in respect to the channel's configuration.
- `IsSolo` bool value representing if the kill is a solo kill or not in respect to the channel's configuration.

To access these values, reference them in double brackets like this {{.Killmail.Victim.Character.Name}} and so on. 

Please [see this page](https://golang.org/pkg/text/template/) for how templates are interpreted and executed.

## On the Killmail Object

The Killmail object is a CREST killmail object. As such, you can expect the values defined there to be completely accessible to your template.

[Here's an example of a kill and it's data, as retrieved from CREST.](https://gist.github.com/vivace-io/fe653fdd29281c1f9651a196706ebc6e)

*PLEASE NOTE that all values with "_str" appended to the end are not included* 

At least for now...
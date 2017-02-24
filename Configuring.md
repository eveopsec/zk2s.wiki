# Configuring zk2s

Configuring zk2s to run is pretty simple. Configuration is parsed in at startup from the specified (or default) configuration file path.

## Example

Below is an example of an acceptable configuration file. For more information on what values mean what, see further down this page, or look at [the source file that models/loads the configuration.](https://github.com/eveopsec/zk2s/blob/master/app/config/config.go)

```
{
  "userAgent": "Your Name <youremail@example.com>",
  "templateFile": "path/to/template/file.tmpl",
  "teams":[
    {
      "botToken":"xoxb-some-superSecretSlackToken",
      "channels":[
        {
          "channelName":"killboard",
          "minimumValue":0,
          "includeAlliances": [
            "Wrong Hole."
          ]
        },
        {
          "channelName":"alliance-general",
          "minimumValue":100000000,
          "includeAlliances": [
            "Wrong Hole."
          ]
        }
      ]
    }
  ]
}

```
## UserAgent (required)

The `userAgent` field is required to run, and is **only** used for identifying you to ZKillboard, providing a way for the developers and so forth. In an ideal world, this is a EVE username and e-mail, or just one of the two. Truth be told, as long as this value is not empty, zk2s will run fine.


## TemplateFile (optional)

If your template file is in a different working directory, or of a different file name, you may specify the relative or absolute file path here. If this value is empty, it is assumed that the template file is `response.tmpl` in the current working directory.

## Teams

The `teams` field is a JSON array of configurations for individual teams. You can have one or more teams specified. Each team has a `botToken` which is used to authenticate API requests to Slack, and zero or more `channels` (see below).

Duplicate teams/tokens are not explicitly forbidden, but it doesn't really make sense to have two different team objects for a single team.

## Channels

Channels each have their own specific filters for when kills are to be posted. You can feel free to create multiple filters for the same channel, bearing in mind that so long as one filter is matched for a given killmail, it will be posted there.

- The fields `includeCharacters`, `includeCorporations`, and `includeAlliances` are JSON arrays of names and/or IDs to which zk2s monitors for kills/losses. Names are case sensitive and must match exactly.
- A filter with no characters/corporations/alliances specified will result in the killmail being rejected. So ensure at least one of these entities is present.
- The field `excludedShips` is a JSON array of ship names and/or Type IDs that are to be excluded in kills/losses, such as pods or shuttles. Names are case sensitive and must match exactly.
- Each channel filter has a min/max ISK value, specified by `minimumValue` and `maximumValue`. If the killmail is not within the domain specified by these two values, it is not posted. A value of 0 or less in either is treated as a having no minimum and/or maximum value.

## Configuring to run as a service
For running and managing the process, I use supervisor. If you use another manager or Windows, you're on your own.

To set up Supervisor to run zk2s on boot or restart on failure: 

1. Create a new file (like `zk2s.conf`) and create a symbolic link (or just copy it over) to supervisor's `conf.d` folder (usually located in `/etc/supervisor/conf.d`

2. Edit the created file to execute the process as per supervisor's way of doing the thing. [Here's an example of a configuration.](https://gist.github.com/vivace-io/d704626484705f62b3929505c25f9885)

3. Restart supervisor with `sudo service supervisor restart`

# Done!

Everything should be set! Run `zk2s start` at any time to start the application.

Want to customize how kills look when posted to slack? [Read this.](https://github.com/vivace-io/zk2s/wiki/Customizing)
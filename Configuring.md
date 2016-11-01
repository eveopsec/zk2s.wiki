# Configuring zk2s

Run `zk2s configure` utility to configure your application initially. After running this command, the configuration file is generated as `cfg.zk2s.json`.

## Teams

With version 1.0 came support for multiple teams on a single bot. As a result, old configurations will no longer work with the latest versions. However, the difference is quite simple. 

Channels are now nested under a new configuration object, a `team`. Each `team` object has its own bot token associated with it, and an array of channels. The channels object remains unchanged with this version, so its simply a matter of copy/pasting the original channels within a nested team object along with the bot token!

## Channels
Channels each have their own specific filters for when kills are to be posted. You can feel free to create multiple filters for the same channel, but this isn't tested for (yet). Identical channel configurations will result in the same kills being posted in duplicate to that channel.

When writing your configuration, consider that:

- If included characters/corporations/alliances are configured, nothing gets posted! So make sure at least one is specified.
- Excluded ships determines what victim's ships are ignored, and can be null/empty.
- Each channel has a min/max ISK value, where if it is not met, the kill is not posted there.
- If `minimumValue` is 0 or unspecified, there is no minimum.
- If `maximumValue` is 0 or unspecified, there is effectively no maximum value to what is posted.

[As an example of what it might look like, here's a configuration I might use for my alliance.](https://gist.github.com/vivace-io/de3dc439a018957e4d5b5078870e11fb). Just be sure to update the `userAgent` and `botToken` fields.

## Configuring to run as a service
For running and managing the process, I use supervisor. If you use another manager or Windows, you're on your own.

To set up Supervisor to run zk2s on boot or restart on failure: 

1. Create a new file (like `zk2s.conf`) and create a symbolic link (or just copy it over) to supervisor's `conf.d` folder (usually located in `/etc/supervisor/conf.d`

2. Edit the created file to execute the process as per supervisor's way of doing the thing. [Here's an example of a configuration!](https://gist.github.com/vivace-io/d704626484705f62b3929505c25f9885)

3. Restart supervisor with `sudo service supervisor restart`

# Done!

Everything should be set! Run `zk2s start` at any time to start the application.

Want to customize how kills look when posted to slack? [Read this.](https://github.com/vivace-io/zk2s/wiki/Customizing)
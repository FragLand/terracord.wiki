## What is XML?
[XML](https://www.w3.org/XML/) is the eXtensible Markup Language. It is an established standard for defining document format. It is commonly used to represent data.

## Why Use XML for Terracord?
The first choice would have been to use [YAML](https://yaml.org/) for the configuration file. However, C# lacks native support for parsing YAML documents. One of the initial design goals of this project was to reduce reliance on 3rd-party libraries. C# also has native support for parsing XML documents. XML was used in favor of [JSON](https://www.json.org/json-en.html) due to JSON's syntax being potentially more prone to errors when end users are expected to maintain the file (fussy placement and use of `{}`, `[]`, and commas).

## Breakdown of `terracord.xml`
This is the header of an XML file. It is required for the XML parser. It defines the version of XML along with the character encoding used in the file.
```xml
<?xml version="1.0" encoding="UTF-8" ?>
```

Anything between `<!--` and `-->` is considered a comment in XML. This particular line denotes the version of Terracord that this configuration file is compatible with.
```xml
<!-- Terracord configuration version 1.2.2 -->
```

This is the opening group section aptly named "configuration". An open element must also be closed later much like in HTML.
```xml
<configuration>
```

A bot token is unique and identifies your bot to Discord's authentication service. You can use [this process](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) to create a Discord bot and generate a token.
```xml
<!-- Discord bot token -->
<bot token="ABC" />
```

A unique channel ID is associated with any text channel you create within a Discord server. You can acquire the channel ID of a text channel using [this process](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).
```xml
<!-- Discord channel ID -->
<channel id="123" />
```

Setting the owner ID enables the Discord bot to know who administers it. This will allow you to submit remote TShock commands. You can [obtain a Discord user ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) using a process similar to retrieving a Discord text channel ID.
```xml
<!-- Discord bot owner ID -->
<owner id="123" />
```

The bot prefix comes before Discord text channel commands (for example: `!help`). The prefix can consist of one or more characters.
```xml
  <!-- Bot command prefix -->
  <command prefix="!" />
```

This option value determines whether (true) or not (false) commands sent from Discord will be visible to Terraria players.
```xml
<!-- Relay bot commands from Discord to players -->
<relay commands="true" />
```

Should Terracord accept TShock commands from Discord? Set this option to `true` if so or `false` otherwise.
```xml
<!-- Toggle execution of TShock commands submitted remotely by Discord bot owner -->
<remote commands="true" />
```

This option value can contain 0 or more space-separated Discord roles. Membership of any of these roles will permit the Discord user to send commands from Discord to TShock.
```xml
<!-- List of space-separated Discord roles authorized to execute TShock commands remotely -->
<authorized roles="Administrators Moderators" />
```

This option sets the Discord bot status. For example, the bot within Discord would show a status of "Playing Terraria".
```xml
<!-- Discord bot game for "playing" status -->
<game status="Terraria" />
```

This option defines the frequency in seconds that the Discord bot should update the Discord text channel topic with the TShock server status. This includes the number of players online, the maximum number of allowed players, the server uptime, and the last topic update time. An `interval` value of `300` (seconds) would be 5 minutes for example. The bot will set the `offline` value as the text channel topic when the relay shuts down.

⚠️ **Do not set this value too low or you may be rate limited.**
```xml
<!-- Topic update interval in seconds and topic to set when relay is offline -->
<topic interval="300" offline="Relay offline" />
```


```xml
  <!-- Terraria broadcast color in RGB -->
  <color red="255" green="215" blue="0" />
```

```xml
<!-- Toggle broadcasts, chat, and world saves displayed in Discord -->
<silence broadcasts="false" chat="false" saves="false" />
```

```xml
<!-- Notify Discord channel of relay availability after restoring the connection -->
<announce reconnect="true" />
```

```xml
<!-- Message sent to Discord text channel when the relay becomes available -->
<available text="**:white_check_mark: Relay available.**" />
```

```xml
<!-- Message sent to Discord text channel when the relay is shutting down -->
<unavailable text="**:octagonal_sign: Relay shutting down.**" />
```

```xml
<!-- Message sent to Discord text channel when a player joins the game -->
<join text="**:green_circle: %p% has joined the server.**" />
```

```xml
<!-- Message sent to Discord text channel when a player leaves the game -->
<leave text="**:red_circle: %p% has left the server.**" />
```

```xml
<!-- Message sent to Discord text channel when a broadcast is sent from the game -->
<broadcast text="**:mega: Broadcast:** %m%" />
```

```xml
<!-- Message sent to Discord text channel when a player chats in the game -->
<player text="**&lt;%p%&gt;** %m%" />
```

```xml
<!-- Message sent to game when a user chats in the Discord text channel -->
<chat text="&lt;%u%@Discord&gt; %m%" />
```

```xml
<!-- Toggle Discord chat displayed in game -->
<ignore chat="false" />
```

```xml
<!-- Log all chat messages -->
<log chat="true" />
```

```xml
<!-- Maximum length allowed in game for received Discord messages (0 = unlimited) -->
<message length="0" />
```

```xml
<!-- Debug mode -->
<debug mode="false" />
```

```xml
<!-- Locale -->
<locale string="en-US" />
```

```xml
<!-- Timestamp format -->
<timestamp format="MM/dd/yyyy HH:mm:ss zzz" />
```

```xml
<!-- Terminate TShock when an error is encountered -->
<exception abort="false" />
```

```xml
</configuration>
```
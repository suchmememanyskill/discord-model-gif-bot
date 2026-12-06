# Discord 3d model gif bot

Converts posted 3d models in a discord channel (stl/3mf/obj/gcode/step) into a .gif that is posted in the same channel.

When installed to a server with the Message Content intent enabled for the app, the bot automatically previews posted 3D models in the same channel.

With a server or user installation, right-click a message and choose **Apps → Preview 3d model** to generate a GIF. This command works without the Message Content intent.

For the bot hosted by **suchmememanyskill**, see the [Privacy Policy](PRIVACY.md) and [Terms of Service](TERMS.md).

![3DBenchy](3DBenchy.gif)

## Setup

The bot detects Message Content access at startup. Set **Message Content Intent** on the **Bot** page of the Discord Developer Portal and restart the bot to change modes.

Docker compose example:
```yml
services:
  discordmodelgifbot:
    image: ghcr.io/suchmememanyskill/discord-model-gif-bot:latest
    restart: unless-stopped
    environment:
      - DISCORD_TOKEN=${TOKEN}
```

### Environment variables

Variable | Default value | Value type | Description
---|---|---|---
DISCORD_TOKEN | None | String | Discord token. Required.
FRAMES_PER_SECOND | 11.0 | Float | Playback speed in frames per second for the output .gif
FRAMES | 88 | Integer | Amount of frames generates
DELETE_OLD_INTERACTIONS | false | Boolean | Deletes old interactions before initialisation. Set this to `true` if the right click apps interaction doesn't show up

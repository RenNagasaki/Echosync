---
tagline: Syncs dialogue progress with your friends so you really experience the story together.
summary: Echosync is a free, unofficial Dalamud plugin for Final Fantasy XIV. An NPC dialogue only moves on once everyone in your group has clicked.
---

## features

- **Shared dialogue:** When you talk to the same NPC, the dialogue only advances once everyone in the group has clicked, so nobody skips ahead.
- **Ready indicator:** A small counter such as `1/2` on the dialogue box shows how many players have clicked.
- **Automatic groups:** Players are grouped by NPC and dialogue line; when you are alone, dialogue advances as usual.
- **No getting stuck:** If someone does not click for 30 seconds, the server grants the step for them.
- **Private channels:** Every channel has a password, so only your group can join.
- **Four languages:** The interface is available in English, German, French and Japanese.

## details

Echosync is a free, unofficial third-party plugin for the Dalamud plugin framework and is not affiliated with Square Enix. A sync server decides when a dialogue moves on, so no client can skip ahead on its own.

You can use the project's public server, whose address is preset, or run your own server, as a Windows download or as a Docker image. The public server only logs the IP addresses of connections and collects no character or game data.

If you like, Echosync syncs only NPCs with a marker above their head, such as quest givers, and connects to the server automatically when the plugin loads.

## install

1. Add this custom repository to Dalamud's experimental plugin sources:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Search for Echosync in the Dalamud plugin installer and install it.
3. Open the settings with `/es`, enter a channel name and a password and share both with your friends.
4. Click Connect and talk to an NPC; the plugin handles the rest.

## requirements

- Final Fantasy XIV with XIVLauncher and Dalamud
- Friends who also use Echosync and join the same channel
- For your own server: Windows or Docker and a port your group can reach

## faq

### Do I have to run my own server?

No. The public server's address is preset; you only need your own server if you want to run it yourself.

### What happens when I talk to an NPC alone?

If nobody from your channel is nearby, the dialogue advances as usual.

### What data does the public server see?

It only logs the IP addresses of connections and collects no character or game data.

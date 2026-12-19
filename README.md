# gaia-butler for Unraid

**Run your Unraid server from Discord: ask in plain words, a local LLM does the rest.**

![gaia-butler: your Unraid server's butler](assets/social.png)

## What it does

gaia-butler is a Discord butler for an Unraid server and its media apps. It runs on a local LLM. The code lives in a
separate private repository; this one holds only what Unraid needs to install the two containers.

## Install

- `templates/butler.xml`: the butler (Discord bot, bridge, the only way out for the agent). Fill in its internal
  address and the address of your local LLM.
- `templates/hermes.xml`: the agent (Hermes Agent, no internet). Fill in the Discord users it may answer.
- `icons/gaia-butler.png`: the container icon. Nothing to fill in.

<p align="center"><img src="icons/gaia-butler.png" alt="Container icon" width="96">&nbsp;&nbsp;&nbsp;<img src="assets/avatar.png" alt="Bot avatar" width="96"></p>
<p align="center"><sub>Container icon in Unraid · the bot in Discord</sub></p>

`gaia-butler-unraid`

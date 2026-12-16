<p align="center"><img src="icons/gaia-butler.png" alt="gaia-butler" width="128"></p>

# gaia-butler for Unraid

Unraid templates and the icon for gaia-butler: a Discord butler that runs an Unraid server and its media apps through
a local language model. The code lives in a separate private repository; this one holds only what Unraid needs to
install the two containers.

- `templates/butler.xml`: the butler (Discord bot, bridge, the only way out for the agent)
- `templates/hermes.xml`: the agent (Hermes Agent, no internet)
- `icons/gaia-butler.png`: the container icon

Install: copy both templates to `/boot/config/plugins/dockerMan/templates-user/` (as `my-butler.xml` and
`my-hermes.xml`), then Docker → Add Container → pick the template. Fill in `OLLAMA_ADDRESS` (your Ollama host and
port) and, in the Hermes template, your Discord user ID.

# Astronautics Wiki

Astronautics stores galaxy layouts separately from planet and moon data so galaxy files link stars to body ids while the celestial body registry also holds each planet and moon definition on its own

Start with [Addon Setup](Addon-Setup.md) if you are adding Astronautics support to a mod then follow the guide that matches what you are building

- [Galaxy and Planet Datapacks](Galaxy-and-Planet-Datapacks.md) for galaxy layouts body definitions and data reload behavior
- [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) for registered body behavior and client renderers
- [Stellar Object Types and Rendering](Stellar-Object-Types-and-Rendering.md) for addon stellar types gravity hooks navigation labels and client renderers
- [Atmosphere and Oxygen API](Atmosphere-and-Oxygen-API.md) for ship room oxygen and custom oxygen supplying blocks
- [Thruster Fuels](Thruster-Fuels.md) for fuel datapacks and the lookup api
- [Ship Physics API](Ship-Physics-API.md) for server side ship callbacks and thrust helpers

Together these guides follow the current Astronautics source for Minecraft 1.21.1 and NeoForge 21.1 and also call out behavior that the current code does not provide

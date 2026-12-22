# Astronautics Wiki

Galaxy files used to carry planet data inline. I moved those definitions into their own registry files after it got harder to follow where a system ended and a world began. Now the galaxy describes how its stars and bodies connect, while each planet and moon has an id that other data can refer to. It takes another file, but the pieces are easier to find when something changes.

The [Addon Setup](Addon-Setup.md) page follows the first steps of bringing Astronautics into an addon. From there, the other guides follow the part being built.

- [Galaxy and Planet Datapacks](Galaxy-and-Planet-Datapacks.md) for galaxy layouts body definitions and data reload behavior
- [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) for registered body behavior and client renderers
- [Stellar Object Types and Rendering](Stellar-Object-Types-and-Rendering.md) for addon stellar types gravity hooks navigation labels and client renderers
- [Atmosphere and Oxygen API](Atmosphere-and-Oxygen-API.md) for ship room oxygen and custom oxygen supplying blocks
- [Thruster Fuels](Thruster-Fuels.md) for fuel datapacks and the lookup api
- [Ship Physics API](Ship-Physics-API.md) for server side ship callbacks and thrust helpers
- [Astra Computer](Astra-Computer.md) for the terminal commands files scripts and built in editor
- [Astra Computer Addons](Astra-Computer-Addons.md) for registering commands applications and script modules

These guides follow the current Astronautics source. I have also called out a few things the code does not do yet, because those small limits can save a lot of guesswork while you build against it.

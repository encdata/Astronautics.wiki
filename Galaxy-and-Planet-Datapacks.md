# Galaxy and Planet Datapacks

Galaxy files arrange stars and refer to celestial body ids while separate registry files define the planets and moons that orbit them

Keep those files separate because galaxy data now expects body ids where inline planet objects used to go

## Add a system

Put galaxy layouts in `data/<namespace>/astronautics/galaxies/` and body definitions in `data/<namespace>/astronautics/celestial_body/`

Since the body file path determines its registry id make sure its `id` field matches that path

The galaxy entry below links a star to one body id

```json
{
  "id": "example:kepler",
  "name": "Kepler System",
  "time_scale": 1.0,
  "stars": [
    {
      "id": "example:kepler_star",
      "name": "Kepler Star",
      "radius": 50000.0,
      "mass": 1.9884e30,
      "bodies": ["example:kepler_b"]
    }
  ]
}
```

Give that body its own registry file at `data/example/astronautics/celestial_body/kepler_b.json`

```json
{
  "id": "example:kepler_b",
  "name": "Kepler B",
  "type": "planet",
  "orbit": { "distance": 120000.0, "period": 30.0 },
  "radius": 1800.0,
  "mass": 5.0e24,
  "gravity_scale": 1.0,
  "environment": { "oxygen": false, "pressure": 0.0 }
}
```

Add `dimension` only to link the body to a dimension that already exists because this field does not create dimensions

Moons follow the same path and can be added to the parent `bodies` list once their registry entries exist

## Body types

Use `type` to select a registered body type and its codec because the built in ids are `astronautics:planet` and `astronautics:moon` while addon types use their own full ids

An unqualified value such as `planet` uses the `astronautics` namespace and optional `type_data` is decoded by the selected type codec

See [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) for the type API

## Patches

Galaxy patches use `replace` by default and run from low to high `priority` so later patches can build on earlier ones

Use `merge` to combine object fields recursively and merge the `stars` and `bodies` lists by id

At equal priority `replace` runs before `merge` while files with the same mode run in resource id order

Use `remove` to remove star ids or body references from a galaxy while keeping the celestial registry entries intact

```json
{
  "id": "astronautics:milky_way",
  "mode": "merge",
  "priority": 10,
  "stars": [
    { "id": "astronautics:sun", "bodies": ["example:kepler_b"] }
  ],
  "remove": ["astronautics:old_planet"]
}
```

Because galaxy patches only change layout data edit the registry definition with the matching body id to change a planet or moon

## Fields and validation

Galaxy and body files require `id` and `name` while bodies also require `type` and each star requires its own `id` and `name`

Stars may also set `position` `radius` `mass` `gravity_scale` `luminosity` `temperature` `visual` and `bodies`

Bodies may set `position` `radius` `mass` `gravity_scale` `orbit` `dimension` `environment` `visual` `type_data` and child `bodies`

Body position offsets its parent and when an orbit exists Astronautics adds that offset to the calculated orbit position

`environment` accepts `oxygen` `gravity` `temperature` `pressure` `air_drag` `custom_skybox` and `sky_rotation_axis`

These values use meters per second squared for gravity degrees Celsius for temperature and kilopascals for pressure while air drag is velocity retention per tick at twenty physics ticks per second

`visual` accepts surface emissive normal and specular textures plus glow rotation layers and nested render settings

For examples the [Earth entry](https://github.com/encdata/Astronautics/blob/main/src/main/resources/data/astronautics/astronautics/celestial_body/earth.json) shows atmosphere scattering and clouds while the [Saturn entry](https://github.com/encdata/Astronautics/blob/main/src/main/resources/data/astronautics/astronautics/celestial_body/saturn.json) shows rings

Orbits require `distance` and `period` and can set `initial_angle` `inclination` `eccentricity` `ascending_node` and `argument_of_periapsis` in degrees with eccentricity as the unitless exception

Galaxy `time_scale` multiplies elapsed in game days before orbit evaluation which makes the effective period `period / time_scale` when the scale is positive

The catalog checks finite positions and time scale plus positive radii nonnegative mass and gravity scales and finite nonnegative stellar luminosity and temperature

Orbit values must be finite with nonnegative distance and eccentricity from zero inclusive to one exclusive while the built in Kepler solver leaves a body at its static position when its period is not positive

The catalog also rejects duplicate celestial ids unknown body types missing body references and duplicate dimension assignments so keep namespaced ids such as `example:kepler_b` unique across the loaded catalog

Environment validation requires finite nonnegative gravity finite temperature and finite nonnegative pressure while air drag must stay between zero and one and the sky axis must be x y or z

Visual values are decoded from their codecs but do not all have physical range checks so valid data is not necessarily physically realistic

## Reload and sync

The galaxy loader applies patches against the server celestial body registry and keeps the previous catalog if validation fails

After a successful reload the server sends the galaxy catalog to connected clients and sends it again when a player joins

The celestial registry uses `CelestialBodyData.CODEC` for both datapack loading and network sync so clients have the body definitions needed to resolve the synced galaxy ids

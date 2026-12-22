# Galaxy and Planet Datapacks

Galaxy files used to carry the planet definitions with them. They now arrange the stars and point to celestial body ids, while the planet and moon definitions live in separate registry files.

That split changes how a system is put together, and yes, it means another file to keep track of. I still prefer it this way: galaxy data describes the relationships, while body files describe the worlds themselves, so a layout change does not have to become a planet rewrite.

## Add a system

Galaxy layouts go in `data/<namespace>/astronautics/galaxies/`. Body definitions go in `data/<namespace>/astronautics/celestial_body/`.

The body file path determines its registry id, so its `id` field needs to match the path.

Here the galaxy entry links a star to one body id. The body itself comes in the next file.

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

The body then gets its own registry file at `data/example/astronautics/celestial_body/kepler_b.json`.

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

The optional `dimension` field links a body to a dimension that already exists. It does not create the dimension.

Moons use the same path. Once a moon has a registry entry, add its id to the parent body's `bodies` list.

## Body types

The `type` field selects a registered body type and its codec. The built in ids are `astronautics:planet` and `astronautics:moon`; addon types use their own full ids.

An unqualified value like `planet` uses the `astronautics` namespace. If `type_data` is present, the selected type's codec reads it.

See [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) for the type API

## Patches

Galaxy patches use `replace` by default. They run from low to high `priority`, which lets later patches build on earlier ones.

With `merge`, object fields combine recursively and the `stars` and `bodies` lists merge by id.

At the same priority, `replace` runs before `merge`. Files with the same mode run in resource id order.

`remove` drops star ids or body references from a galaxy, while leaving the celestial registry entries intact.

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

Patches only change the galaxy layout. I keep that boundary because moving a body reference should not silently rewrite the planet itself; edit the registry definition with the matching body id when the world needs to change.

## Fields and validation

Galaxy and body files both need `id` and `name`. Bodies also need `type`, and each star needs its own `id` and `name`.

Stars can also set `position`, `radius`, `mass`, `gravity_scale`, `luminosity`, `temperature`, `visual`, and `bodies`.

Bodies can set `position`, `radius`, `mass`, `gravity_scale`, `orbit`, `dimension`, `environment`, `visual`, `type_data`, and child `bodies`.

`position` offsets the body from its parent. When an orbit is present, Astronautics adds that offset to the calculated orbit position.

`environment` accepts `oxygen`, `gravity`, `temperature`, `pressure`, `air_drag`, `custom_skybox`, and `sky_rotation_axis`.

Gravity is in meters per second squared, temperature in degrees Celsius, and pressure in kilopascals. `air_drag` is velocity retention per tick, with twenty physics ticks per second.

`visual` accepts surface, emissive, normal, and specular textures, along with glow, rotation, layers, and nested render settings.

The [Earth entry](https://github.com/encdata/Astronautics/blob/main/src/main/resources/data/astronautics/astronautics/celestial_body/earth.json) is a useful example of atmosphere scattering and clouds. The [Saturn entry](https://github.com/encdata/Astronautics/blob/main/src/main/resources/data/astronautics/astronautics/celestial_body/saturn.json) shows rings.

Orbits need `distance` and `period`. They can also set `initial_angle`, `inclination`, `eccentricity`, `ascending_node`, and `argument_of_periapsis` in degrees; eccentricity is unitless.

Galaxy `time_scale` multiplies elapsed in game days before orbit evaluation. When it is positive, the effective period is `period / time_scale`.

The catalog checks that positions and time scale are finite, radii are positive, mass and gravity scales are nonnegative, and stellar luminosity and temperature are finite and nonnegative.

Orbit values must be finite. Distance must be nonnegative, and eccentricity must be at least zero but less than one. If the period is not positive, the built in Kepler solver leaves the body at its static position.

The catalog also rejects duplicate celestial ids, unknown body types, missing body references, and duplicate dimension assignments. Namespaced ids like `example:kepler_b` therefore need to stay unique across the loaded catalog.

For `environment`, gravity and pressure must be finite and nonnegative, and temperature must be finite. Air drag must be between zero and one, while the sky axis must be `x`, `y`, or `z`.

Visual values are decoded by their codecs, but not all have physical range checks. A value can be valid data without being physically realistic.

## Reload and sync

The galaxy loader applies patches against the server celestial body registry. If validation fails, it keeps the previous catalog.

After a successful reload, the server sends the galaxy catalog to connected clients. It sends the catalog again when a player joins.

The celestial registry uses `CelestialBodyData.CODEC` for datapack loading and network sync. That gives clients the body definitions they need to resolve the synced galaxy ids.

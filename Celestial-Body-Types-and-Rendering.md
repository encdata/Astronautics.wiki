# Celestial Body Types and Rendering

The built in planet and moon types cover the usual case, but they cannot know what every addon wants to do. I did not want an addon to replace the whole body just to change one part of it, so a body type can bring its own codec and callbacks instead.

The codec reads the type data. Callbacks can extend gravity, atmosphere, orbit previews, and navigation labels, so a type can add just the behavior it needs.

## Register a body type

The body type enters the registry through a deferred register attached to the mod event bus from the mod constructor.

```java
public final class TidalWorldType implements CelestialBodyType<TidalWorldType.Data> {
    public static final TidalWorldType INSTANCE = new TidalWorldType();
    private static final Codec<Data> CODEC = RecordCodecBuilder.create(instance -> instance.group(
            Codec.DOUBLE.fieldOf("locked_face_degrees").forGetter(Data::lockedFaceDegrees)
    ).apply(instance, Data::new));

    public record Data(double lockedFaceDegrees) {}

    @Override
    public Codec<Data> dataCodec() {
        return CODEC;
    }
}
```

The registration is the same flow shown in [Addon Setup](Addon-Setup.md): register `TidalWorldType.INSTANCE` through `AstronauticsCelestialApi.createBodyTypes` and `attachBodyTypes`.

Once registered, the type can be selected by its full id in the body's `type` field. Its codec data goes in `type_data`.

```json
{
  "id": "example:kepler_b",
  "name": "Kepler B",
  "type": "example:tidal_world",
  "type_data": { "locked_face_degrees": 0.0 }
}
```

Astronautics caches the decoded result for each catalog body, so the data is expected to stay immutable while it is in the cache.

If your code already has a `RegistryAccess`, `AstronauticsCelestialApi.body(registryAccess, id)` gives you an optional body definition.

## Add behavior

This is meant to be additive. Override the callbacks your type needs, and let the built in behavior keep handling the rest. That way a custom gravity rule does not also force you to take over atmosphere or navigation.

For gravity, `providesAdditionalGravityField` keeps a zero mass body in the gravity source set. `addGravityField` adds acceleration and can also update the row major 3 by 3 gradient array.

The displacement points from the field sample to the body center. The gradient may be null.

For atmosphere, `environment` supplies the resolved properties. `atmosphericDensity` returns density relative to Earth sea level and takes altitude in catalog blocks.

For orbit behavior, `orbitOffsetAt` can provide a custom offset in the parent frame. An empty optional leaves the position to the standard Kepler orbit.

`orbitPreview` gives navigation its preview metadata without changing the position from `orbitOffsetAt`.

`navigationLabelKey` returns the translation key used for the body's category label.

## Register a renderer

Renderers are client side and use the same id as the body type. A `CelestialBodyRenderer` draws the surface through `render(CelestialBodyRenderContext context)`.

```java
AstronauticsClientApi.registerCelestialBodyRenderer(
        ResourceLocation.fromNamespaceAndPath("example", "tidal_world"),
        new TidalWorldRenderer());
```

The renderer registration follows the body type and lives in a client only event handler.

`CelestialBodyRenderContext` carries the pose stack, buffer source, body and observer positions, suns, time, and view. Its `renderView` identifies which view is being drawn, which matters for details that belong in only one of them.

Pass the registered type instance to `context.typeData(TidalWorldType.INSTANCE)` to read its cached `TidalWorldType.Data`.

Your `render` method takes over the default surface pass. Astronautics still draws the configured atmosphere afterward, so a custom surface can keep using the built in atmosphere pass.

For glow, the custom renderer returns true when it handled that pass. Otherwise Astronautics draws its default glow.

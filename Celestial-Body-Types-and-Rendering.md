# Celestial Body Types and Rendering

When built in planet and moon behavior is not enough register a body type with its own codec and the callbacks that addon needs

That codec reads the type data while its callbacks can also extend gravity atmosphere orbit previews and navigation labels

## Register a body type

Create a body type deferred register then attach it to the mod event bus from your mod constructor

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

As shown in [Addon Setup](Addon-Setup.md) register `TidalWorldType.INSTANCE` through `AstronauticsCelestialApi.createBodyTypes` and `attachBodyTypes`

Once that registration exists use its full id in the body `type` field and put codec data in `type_data`

```json
{
  "id": "example:kepler_b",
  "name": "Kepler B",
  "type": "example:tidal_world",
  "type_data": { "locked_face_degrees": 0.0 }
}
```

Astronautics caches the codec result for each catalog body so decoded data must stay immutable

When code already has a `RegistryAccess` use `AstronauticsCelestialApi.body(registryAccess, id)` to look up an optional definition

## Add behavior

Override only the callbacks your type needs so each one can own the part of body behavior that is actually custom

For gravity `providesAdditionalGravityField` keeps a zero mass body in the gravity source set while `addGravityField` accumulates acceleration and may update the row major 3 by 3 gradient array

The displacement arguments point from the field sample to the body center and the gradient may be null

For atmosphere `environment` supplies the resolved properties while `atmosphericDensity` returns density relative to earth sea level using altitude in catalog blocks

For orbit behavior `orbitOffsetAt` can provide a custom parent frame offset and should return an empty optional when the standard Kepler orbit should be used

`orbitPreview` gives navigation the metadata it needs without changing the position returned by `orbitOffsetAt`

Finally `navigationLabelKey` returns the translation key for the body category label

## Register a renderer

Renderers are client side and use the same body type id so implement `CelestialBodyRenderer` and draw the surface from `render(CelestialBodyRenderContext context)`

```java
AstronauticsClientApi.registerCelestialBodyRenderer(
        ResourceLocation.fromNamespaceAndPath("example", "tidal_world"),
        new TidalWorldRenderer());
```

Register the renderer only after its body type exists and keep that registration in a client only event handler

Each call receives the pose stack buffer source body and observer positions suns time and view through `CelestialBodyRenderContext` so check `renderView` before drawing view specific details

Pass the registered type instance to `context.typeData(TidalWorldType.INSTANCE)` to decode its cached `TidalWorldType.Data`

Your `render` method replaces the default surface pass while Astronautics still draws the configured atmosphere afterward so custom surface rendering can also use the built in atmosphere pass

For glow return true only when the custom renderer handled that pass otherwise Astronautics uses its default glow

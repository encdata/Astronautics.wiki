# Stellar Object Types and Rendering

Galaxy data still defines each star, while its registered type gives addons somewhere to add behavior without taking over the shared star data.

That separation is useful when an addon only needs to change how a star behaves. Its position and shared properties stay in the galaxy entry, and its type carries the addon specific part.

## Register a stellar type

First, implement `StellarObjectType<T>` and give it a codec for the data your type needs.

```java
public final class CompactStarType implements StellarObjectType<CompactStarType.Data> {
    public static final CompactStarType INSTANCE = new CompactStarType();
    private static final Codec<Data> CODEC = RecordCodecBuilder.create(instance -> instance.group(
            Codec.DOUBLE.fieldOf("spin").forGetter(Data::spin),
            Codec.DOUBLE.fieldOf("accretion_rate").forGetter(Data::accretionRate)
    ).apply(instance, Data::new));

    public record Data(double spin, double accretionRate) {}

    @Override
    public Codec<Data> dataCodec() {
        return CODEC;
    }
}
```

The type is registered through `AstronauticsStellarApi.createTypes` and attached with `attachTypes`. [Addon Setup](Addon-Setup.md) has the surrounding setup context.

The built in type id is `astronautics:star`. Stars without a `type` field keep their current behavior.

## Add a typed star to a galaxy

Once the type is registered, select it from a star entry using its full id. The codec data belongs in `type_data`.

```json
{
  "id": "example:kepler_star",
  "name": "Kepler Star",
  "type": "example:compact_star",
  "type_data": {
    "spin": 0.7,
    "accretion_rate": 0.12
  },
  "radius": 50000.0,
  "mass": 1.9884e30,
  "gravity_scale": 1.0,
  "luminosity": 1.0,
  "temperature": 5772.0,
  "bodies": ["example:kepler_b"]
}
```

The usual star fields still supply position, gravity, lighting, visuals, and planet references. The selected type codec reads `type_data`.

Galaxy sync carries the type id and data through the galaxy codec, and the type registry is synced to clients as well.

That means every client needs the addon that registers the type. Its behavior comes from code, so the data alone is not enough.

## Add gravity and navigation behavior

Once the type is registered, override only the callbacks it needs.

For gravity, `providesAdditionalGravityField` keeps a star in the source list when its configured mass or gravity scale is zero. `addGravityField` then adds to the normal stellar field.

The displacement points from the field sample toward the star center. The callback accumulates acceleration in place and may also receive a row major 3 by 3 gradient array.

For navigation, `navigationLabelKey` returns the translation key for the star's category, and the matching addon language entry gives the navigation table a translated label.

Astronautics caches decoded type data for the active catalog, so codec results should stay immutable.

During reload, the catalog checks the type id, codec data, and navigation label. If any of them are invalid, Astronautics keeps the previous catalog active.

## Register a stellar renderer

For a custom appearance, `StellarObjectRenderer` provides the rendering behavior and is registered on the client after the stellar type registry is ready.

```java
AstronauticsClientApi.registerStellarObjectRenderer(
        ResourceLocation.fromNamespaceAndPath("example", "compact_star"),
        new CompactStarRenderer());
```

As in [Addon Setup](Addon-Setup.md), keep this client rendering code in a client only `FMLClientSetupEvent` handler.

The renderer receives a `StellarObjectRenderContext` with the star, its position, observer position, other suns, pose stack, buffers, time, render scale, and atmospheric transmission. `renderView` tells you whether it is drawing the sky or the navigation table.

Decoded type data is available through `context.typeData(CompactStarType.INSTANCE)`.

Your `render` method replaces Astronautics' default stellar volume in both views. The configured star atmosphere is still drawn afterward.

The optional `renderGlow` method handles the sky bloom pass. A true result means the custom renderer drew it; otherwise Astronautics uses the default stellar glow.

Astronautics skips the bloom pass when the star visual disables glow. `cameraForward` is null when that pass runs.

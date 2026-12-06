# Stellar Object Types and Rendering

Galaxy data defines each star while its registered type supplies addon specific data and behavior

Keep a star's position and shared properties in the galaxy entry then use its type for behavior that an addon needs to extend

## Register a stellar type

Start by implementing `StellarObjectType<T>` with a codec for the data that belongs to your type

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

Then create a deferred register with `AstronauticsStellarApi.createTypes` and attach it to the mod event bus with `attachTypes` as shown in [Addon Setup](Addon-Setup.md)

The built in type id is `astronautics:star` so existing stars without a `type` field keep their current behavior

## Add a typed star to a galaxy

Once the type is registered select it from a star entry with its full id and provide the codec data in `type_data`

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

The existing star fields continue to supply position gravity lighting visuals and planet references while the selected type codec reads `type_data`

Galaxy sync carries the type id and data through the galaxy codec and the type registry syncs to clients too

Every client therefore needs the addon that registers the type because its behavior comes from code

## Add gravity and navigation behavior

After the type is registered override only the callbacks it needs

For gravity `providesAdditionalGravityField` keeps the star in the source list when its configured mass or gravity scale is zero while `addGravityField` adds to the normal stellar field

The displacement points from the field sample toward the star center
The callback accumulates acceleration in place and receives an optional row major 3 by 3 gradient array

For navigation return a translation key from `navigationLabelKey` to set the category shown for the star
Add that key to your addon language files because the navigation table displays it as a translated label

Astronautics caches decoded type data for the active catalog so keep codec results immutable

The catalog checks the type id codec data and navigation label during reload
If any of them are invalid Astronautics keeps the previous catalog active

## Register a stellar renderer

For a custom appearance implement `StellarObjectRenderer` and register it on the client after the stellar type registry has finished registration

```java
AstronauticsClientApi.registerStellarObjectRenderer(
        ResourceLocation.fromNamespaceAndPath("example", "compact_star"),
        new CompactStarRenderer());
```

Keep client rendering code in a client only `FMLClientSetupEvent` handler as shown in [Addon Setup](Addon-Setup.md)

The renderer receives a `StellarObjectRenderContext` with the star its position observer position other suns pose stack buffers time render scale and atmospheric transmission
Use `renderView` to distinguish sky rendering from the navigation table

Read the decoded type data with `context.typeData(CompactStarType.INSTANCE)`

Your `render` method replaces Astronautics default stellar volume in both views while Astronautics continues to draw the configured star atmosphere

The optional `renderGlow` method handles the sky bloom pass
Return true only when the custom renderer drew that pass otherwise Astronautics uses the default stellar glow

Astronautics skips the bloom pass when the star visual disables glow and `cameraForward` is null when the pass runs

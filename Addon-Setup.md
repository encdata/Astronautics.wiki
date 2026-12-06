# Addon Setup

These examples target NeoForge 21.1 and use the public classes under `com.encdata.astronautics.api`

Before following them make Astronautics available on the addon compile classpath because this source checkout does not declare a published Maven coordinate

## Register an API registry

Create each deferred register with the Astronautics API then attach it to the mod event bus from your mod constructor

```java
public final class ExampleBodyTypes {
    public static final DeferredRegister<CelestialBodyType<?>> TYPES =
            AstronauticsCelestialApi.createBodyTypes(ExampleMod.MOD_ID);

    static {
        TYPES.register("tidal_world", () -> TidalWorldType.INSTANCE);
    }
}
```

Stellar types use the same deferred register flow with `AstronauticsStellarApi.createTypes` and `attachTypes`

```java
public final class ExampleStellarTypes {
    public static final DeferredRegister<StellarObjectType<?>> TYPES =
            AstronauticsStellarApi.createTypes(ExampleMod.MOD_ID);

    static {
        TYPES.register("compact_star", () -> CompactStarType.INSTANCE);
    }
}
```

```java
@Mod(ExampleMod.MOD_ID)
public final class ExampleMod {
    public static final String MOD_ID = "example";

    public ExampleMod(IEventBus modEventBus) {
        AstronauticsCelestialApi.attachBodyTypes(modEventBus, ExampleBodyTypes.TYPES);
        AstronauticsStellarApi.attachTypes(modEventBus, ExampleStellarTypes.TYPES);
        AstronauticsShipApi.attachPhysicsSystems(modEventBus, ExamplePhysicsSystems.SYSTEMS);
    }
}
```

The constructor attaches the deferred registers through the same lifecycle and NeoForge fills their entries after the mod constructors run

Wait until registration has finished before querying a registry because its entries are unavailable during mod construction

## Keep client classes on the client

Celestial renderers use Minecraft client classes so register them during `FMLClientSetupEvent` from a client only mod bus handler after their type registries are available

```java
@EventBusSubscriber(modid = ExampleMod.MOD_ID, value = Dist.CLIENT, bus = EventBusSubscriber.Bus.MOD)
public final class ExampleClientEvents {
    @SubscribeEvent
    public static void onClientSetup(FMLClientSetupEvent event) {
        event.enqueueWork(() -> {
            AstronauticsClientApi.registerCelestialBodyRenderer(
                    ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "tidal_world"),
                    new TidalWorldRenderer());
            AstronauticsClientApi.registerStellarObjectRenderer(
                    ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "compact_star"),
                    new CompactStarRenderer());
        });
    }
}
```

Keep renderer references out of common setup because a dedicated server does not load the Minecraft client classes

## Choose the data path that fits

Use datapack files for galaxy layouts planet and moon definitions and thruster fuel values
Use code registration for celestial types renderers and ship physics callbacks

Follow [Galaxy and Planet Datapacks](Galaxy-and-Planet-Datapacks.md) for universe data
For addon behavior see [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) or [Stellar Object Types and Rendering](Stellar-Object-Types-and-Rendering.md)
For engine fuel values see [Thruster Fuels](Thruster-Fuels.md)

NeoForge explains the event buses and deferred registers in its [1.21.1 registry guide](https://docs.neoforged.net/docs/1.21.1/concepts/registries/) and [1.21.1 event guide](https://docs.neoforged.net/docs/1.21.1/concepts/events/)

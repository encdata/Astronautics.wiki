# Addon Setup

The examples use the public classes under `com.encdata.astronautics.api`. The first part is easy to get almost right: attach the registers early, then wait until registration has finished before asking them for entries. It is easy to miss that timing because the setup looks complete while the entries are still on their way.

Before getting into the examples, make sure Astronautics is on your addon's compile classpath. This checkout does not declare a published Maven coordinate, so there is no dependency coordinate to copy into Gradle.

## Register an API registry

Each type begins with a deferred register from the matching Astronautics API, attached to the mod event bus from the mod constructor.

```java
public final class ExampleBodyTypes {
    public static final DeferredRegister<CelestialBodyType<?>> TYPES =
            AstronauticsCelestialApi.createBodyTypes(ExampleMod.MOD_ID);

    static {
        TYPES.register("tidal_world", () -> TidalWorldType.INSTANCE);
    }
}
```

Stellar types follow the same pattern. The names are a little shorter here: `AstronauticsStellarApi.createTypes` and `attachTypes`.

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

The constructor attaches these registers to the mod lifecycle. Their entries arrive after mod constructors have run, so this is the place to set things up, not to look them up. That distinction is easy to miss when the register declaration is sitting right beside code that wants to use it.

Then, once registration has finished, the entries are ready to query. Keeping that lookup on the later side saves a confusing startup failure.

## Keep client classes on the client

The renderer setup comes later in the lifecycle. Celestial renderers depend on client classes, so I register them during `FMLClientSetupEvent` from a client only mod bus handler, after the type registries are available.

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

That client boundary is easy to cross by accident. Renderer references stay out of common setup, since a dedicated server does not load client classes and a common class that refers to them can break startup.

## Choose the data path that fits

I use datapack files for galaxy layouts, planet and moon definitions, and thruster fuel values. Those are the parts people may want to change without adding another type to code.

Code registration is for celestial types, renderers, and ship physics callbacks. When an addon needs to provide behavior, that is where it belongs.

The [Galaxy and Planet Datapacks](Galaxy-and-Planet-Datapacks.md) page covers universe data. For addon behavior, see [Celestial Body Types and Rendering](Celestial-Body-Types-and-Rendering.md) or [Stellar Object Types and Rendering](Stellar-Object-Types-and-Rendering.md). Engine fuel values live in [Thruster Fuels](Thruster-Fuels.md). The computer extension points are covered in [Astra Computer Addons](Astra-Computer-Addons.md).

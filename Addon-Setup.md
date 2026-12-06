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

```java
@Mod(ExampleMod.MOD_ID)
public final class ExampleMod {
    public static final String MOD_ID = "example";

    public ExampleMod(IEventBus modEventBus) {
        AstronauticsCelestialApi.attachBodyTypes(modEventBus, ExampleBodyTypes.TYPES);
        AstronauticsShipApi.attachPhysicsSystems(modEventBus, ExamplePhysicsSystems.SYSTEMS);
    }
}
```

The constructor attaches both registries through the same lifecycle so their entries are ready after NeoForge finishes registration

Wait until registration has finished before querying either registry because NeoForge registers entries after the mod constructors and those entries are also unavailable during construction

## Keep client classes on the client

Celestial renderers use Minecraft client classes so register them during `FMLClientSetupEvent` from a client only mod bus handler after the body type registry is available

```java
@EventBusSubscriber(modid = ExampleMod.MOD_ID, value = Dist.CLIENT, bus = EventBusSubscriber.Bus.MOD)
public final class ExampleClientEvents {
    @SubscribeEvent
    public static void onClientSetup(FMLClientSetupEvent event) {
        event.enqueueWork(() -> AstronauticsClientApi.registerCelestialBodyRenderer(
                ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "tidal_world"),
                new TidalWorldRenderer()));
    }
}
```

Keep renderer references out of common setup because a dedicated server does not load the Minecraft client and would also fail to resolve those client classes

## Choose the data path that fits

Use datapack files for planet and moon definitions and thruster fuel values while code registration is for body types renderers and ship physics callbacks

Once setup is complete follow [Galaxy and Planet Datapacks](Galaxy-and-Planet-Datapacks.md) for body data and [Thruster Fuels](Thruster-Fuels.md) for fuel entries

NeoForge explains the event buses and deferred registers in its [1.21.1 registry guide](https://docs.neoforged.net/docs/1.21.1/concepts/registries/) and [1.21.1 event guide](https://docs.neoforged.net/docs/1.21.1/concepts/events/)

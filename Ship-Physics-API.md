# Ship Physics API

An addon can register a `ShipPhysicsSystem` to run during each valid ship physics step.

Sable already owns the underlying physics callbacks, so this registry is an optional Astronautics layer rather than a replacement for them. I wanted a simpler per ship entry point for addons, but not at the cost of hiding the Sable hooks when an addon needs more control. Astronautics listens to `SableEventPlatform.INSTANCE.onPhysicsTick`, walks the server ship sublevels, and dispatches registered systems for each valid rigid body handle.

Sable may run several physics steps in one game tick, and reports each step in seconds. That means this callback can run more than once per game tick.

I added this wrapper for addons that want per ship dispatch or the Astronautics thrust force group helper. It handles the sublevel walk and only calls systems with valid ship handles.

## Register a system

The deferred register comes from `AstronauticsShipApi.createPhysicsSystems` and attaches to the mod event bus through `attachPhysicsSystems`.

```java
public final class ExamplePhysicsSystems {
    public static final DeferredRegister<ShipPhysicsSystem> SYSTEMS =
            AstronauticsShipApi.createPhysicsSystems(ExampleMod.MOD_ID);

    static {
        SYSTEMS.register("solar_sail", SolarSailSystem::new);
    }
}
```

As in [Addon Setup](Addon-Setup.md), attach `ExamplePhysicsSystems.SYSTEMS` from the mod constructor.

## Apply thrust

`ShipPhysicsContext.applyThrust` takes a ship local position and force. The context multiplies the force by the physics time step.

If the impulse is already calculated, `applyThrustImpulse` takes a ship local position and an impulse in newton seconds.

```java
public final class SolarSailSystem implements ShipPhysicsSystem {
    @Override
    public void physicsTick(ShipPhysicsContext context) {
        context.applyThrust(new Vector3d(), new Vector3d(0.0, 0.0, 1.0));
    }
}
```

This example applies constant force on every callback. A real system will need to check when it should run.

Every registered system runs for every valid server ship on every Sable physics callback. The work grows with both ship count and system count, so keep each callback bounded.

There are no built in `ShipPhysicsSystem` entries at the moment. I left this as an addon extension point, while built in gravity and thruster behavior keeps using the existing bridge and block actor callbacks.

For general Sable integrations, the registry may not be the right hook. Direct Sable hooks give addons more control, including raw `SubLevelPhysicsSystem` pre physics access and the post physics callback at `SableEventPlatform.INSTANCE.onPostPhysicsTick`.

## Other ship helpers

For other ship operations, `AstronauticsShipApi.findShip` searches for a live ship near an entity within a finite nonnegative maximum distance. `transferShip` has overloads for moving a player, with or without a ship sublevel, to a destination server level.

These signatures expose Sable types such as `ServerSubLevel` and `RigidBodyHandle`, so addon code needs Sable on its compile classpath.

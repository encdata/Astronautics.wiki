# Ship Physics API

Register a `ShipPhysicsSystem` when an addon wants a callback for each valid ship physics step

This is an optional Astronautics layer over Sable rather than a Sable registry because Astronautics subscribes to `SableEventPlatform.INSTANCE.onPhysicsTick` then walks server ship sublevels and dispatches this registry for each valid rigid body handle

Sable can run several physics steps during one game tick and reports each step in seconds so this callback may run more than once per game tick

Use this wrapper when per ship dispatch and the Astronautics thrust force group helper are useful because it saves addons from repeating the sublevel traversal and also keeps callbacks tied to valid ship handles

## Register a system

Create the deferred register with `AstronauticsShipApi.createPhysicsSystems` then attach it to the mod event bus with `attachPhysicsSystems`

```java
public final class ExamplePhysicsSystems {
    public static final DeferredRegister<ShipPhysicsSystem> SYSTEMS =
            AstronauticsShipApi.createPhysicsSystems(ExampleMod.MOD_ID);

    static {
        SYSTEMS.register("solar_sail", SolarSailSystem::new);
    }
}
```

As shown in [Addon Setup](Addon-Setup.md) attach `ExamplePhysicsSystems.SYSTEMS` from the mod constructor

## Apply thrust

Use `ShipPhysicsContext.applyThrust` with a ship local position and force when the context should multiply that force by the physics time step

For an impulse that is already calculated use `applyThrustImpulse` with a ship local position and an impulse measured in newton seconds

```java
public final class SolarSailSystem implements ShipPhysicsSystem {
    @Override
    public void physicsTick(ShipPhysicsContext context) {
        context.applyThrust(new Vector3d(), new Vector3d(0.0, 0.0, 1.0));
    }
}
```

This example applies a constant force on every callback so a real system must check its own conditions first

Because Astronautics runs every registered system for every valid server ship on every Sable physics tick callback work grows with ship and system count and must stay bounded

The current mod registers no built in `ShipPhysicsSystem` entries so this remains an addon extension point while built in gravity and thruster behavior uses the existing bridge and block actor callbacks

You do not need this registry for general Sable integrations because direct Sable hooks give addons more control when they need the raw `SubLevelPhysicsSystem` pre physics access or the post physics callback through `SableEventPlatform.INSTANCE.onPostPhysicsTick`

## Other ship helpers

For other ship operations `AstronauticsShipApi.findShip` searches for a live ship near an entity using a finite nonnegative maximum distance while `transferShip` provides overloads for moving a player and optionally a ship sublevel to a destination server level

These signatures expose Sable types such as `ServerSubLevel` and `RigidBodyHandle` so addon code needs Sable available at compile time

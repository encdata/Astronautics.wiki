# Thruster Fuels

Thruster fuel properties come from datapack files, not a code registry. I kept the fuel definition separate from the fluid because a registered fluid does not say how an Astronautics thruster should use it. That extra file can feel like one more hoop, but it keeps fluid registration and thruster tuning from being tangled together.

The lookup API only reads the active definitions, though, so the fuel file still needs a registered fluid behind it to work.

## Add a fuel entry

Each entry lives under `data/<namespace>/astronautics/fuels/`, and its path matches the fluid id in the `fluid` field.

```text
data/example/astronautics/fuels/rocket_ethanol.json
```

```json
{
  "fluid": "example:rocket_ethanol",
  "efficiency": 0.45,
  "thrust_multiplier": 0.55,
  "fuel_consumption": 10,
  "required_thruster_tier": 1,
  "max_acceleration": 8.0,
  "max_speed": 40.0
}
```

The fluid needs to be registered by a mod before Astronautics can use its fuel data.

## Query a fuel

```java
ResourceLocation fluidId = ResourceLocation.fromNamespaceAndPath("example", "rocket_ethanol");
Optional<ThrusterFuel> fuel = AstronauticsThrusterApi.fuel(fluidId);
boolean accepted = AstronauticsThrusterApi.isFuel(fluidId);
```

Efficiency and fuel consumption must be finite and positive, and the required tier must be positive. Thrust multiplier, maximum acceleration, and maximum speed must be finite and nonnegative.

Lower efficiency means more fuel use. The thrust multiplier scales thrust, while fuel consumption controls how quickly the tank drains.

Required tier limits which thruster tier accepts the fluid. Maximum acceleration limits RCS and stabilization force, while maximum speed limits RCS speed.

There is no shared physical unit defined for every field, so check the built in values and thruster implementation before tuning a custom engine.

On reload, Astronautics replaces the fuel map. Invalid entries are logged and skipped, while valid entries from that reload stay available.

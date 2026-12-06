# Thruster Fuels

Thruster fuel properties come from datapack files rather than a code registry which means registering a fluid alone does not make it usable by Astronautics thrusters

The lookup API reads the active definitions but does not register or change them so the fuel file also needs a registered fluid to work

## Add a fuel entry

Save a file under `data/<namespace>/astronautics/fuels/` and make sure its path matches the fluid id in the `fluid` field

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

The fluid itself must already be registered by a mod before its fuel data can be used

## Query a fuel

```java
ResourceLocation fluidId = ResourceLocation.fromNamespaceAndPath("example", "rocket_ethanol");
Optional<ThrusterFuel> fuel = AstronauticsThrusterApi.fuel(fluidId);
boolean accepted = AstronauticsThrusterApi.isFuel(fluidId);
```

The file requires finite positive efficiency and fuel consumption plus a positive required tier while thrust multiplier maximum acceleration and maximum speed must be finite and nonnegative

Lower efficiency increases fuel use while thrust multiplier scales thrust and fuel consumption controls how quickly the tank drains

Required tier limits which thruster tier accepts the fluid while maximum acceleration limits RCS and stabilization force and maximum speed limits RCS speed

Because the source does not define a shared physical unit for every field check the built in values and thruster implementation before tuning a custom engine

On reload Astronautics replaces the fuel map so invalid entries are logged and skipped while valid entries from that reload remain available

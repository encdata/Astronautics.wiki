# Atmosphere and Oxygen API

The current atmosphere system tracks oxygen in sealed rooms on worlds and ships and lets powered providers add oxygen to them

Although `AtmosphereState` exposes gas species in a map only oxygen is tracked today so providers should also supply oxygen rather than assume other gases are simulated

## Add an oxygen provider

Implement `OxygenProvider` on a server side block entity or another object with a stable block position because the room system finds providers by level and position

The provider supplies that information through `getLevel` `getBlockPos` `isRemoved` `isPowered` and `hasAvailableOxygen` and the room system skips it until both power and oxygen are available

When the room scanner calls `supplyOxygen` remove only what the provider actually supplied and report that amount in moles while respecting `request.maximumTransferMoles()`

Register the provider while it is loaded and live then unregister it when it is removed so the server does not keep a stale provider

```java
AstronauticsAtmosphereApi.registerOxygenProvider(provider);
AstronauticsAtmosphereApi.unregisterOxygenProvider(provider);
```

For a provider inside a Sable ship sublevel use the overload that also takes `ServerSubLevel` so the room system can resolve its ship context

After a change that affects the nearby room such as adding or removing oxygen stock call `requestAtmosphereRescan` so the room can be checked again

## Read room state

Use `canBreathe` for a player breathing check and `isInPressurizedRoom` for a living entity room check

When code needs the room values `oxygenAt` returns moles partial pressure volume seal state and leak state while `atmosphereAt` wraps the same data in `AtmosphereState` for either an entity or a level and position

That state currently contains only Astronautics oxygen and uses the configured room temperature constant

Suit code can also read and write stored oxygen through `getStoredOxygen` `setStoredOxygen` `extractOxygen` and `insertOxygen` while `consumeSuitOxygen` and `hasSealedSuit` provide the matching checks

For those calculations the API exposes `SUIT_CAPACITY` `MOLES_PER_UNIT` `BREATHING_MOLES_PER_SECOND` `TARGET_OXYGEN_PRESSURE_PA` `GAS_CONSTANT` `ROOM_TEMPERATURE_K` and the `OXYGEN` species id

## Implementing transfer safely

Use `OxygenTransferRequest` and `OxygenTransferResult` so providers use the same transfer unit as the room scanner

Both request and result values are moles so report only the oxygen removed from storage because the room system adds exactly that amount

Room pressure follows from free volume and oxygen partial pressure which means providers should supply oxygen rather than trying to set pressure directly

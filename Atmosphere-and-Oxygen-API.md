# Atmosphere and Oxygen API

The atmosphere system currently tracks oxygen in sealed rooms on worlds and ships. Powered providers can add oxygen to those rooms, which is enough for the breathing and suit systems to share one source of room state.

There is a little gap between how broad the data shape looks and what the system simulates today. `AtmosphereState` exposes gas species as a map, but only oxygen is tracked. I would rather call that out plainly than let the map suggest the other gases are already there.

## Add an oxygen provider

An oxygen provider can be a server side block entity or another object with a stable block position. The room system finds it by level and position, so those need to stay meaningful while the provider is registered.

`getLevel`, `getBlockPos`, `isRemoved`, `isPowered`, and `hasAvailableOxygen` tell the room system what it needs to know. A provider is skipped until it is powered and has oxygen available.

When the room scanner calls `supplyOxygen`, the provider reports only what it can actually supply, measured in moles and capped by `request.maximumTransferMoles()`.

The provider is registered while it is loaded and live, then unregistered when removed. It is a small bit of lifecycle bookkeeping, but missing it leaves the server holding a provider that is no longer there.

```java
AstronauticsAtmosphereApi.registerOxygenProvider(provider);
AstronauticsAtmosphereApi.unregisterOxygenProvider(provider);
```

For a provider inside a Sable ship sublevel, the overload that also takes `ServerSubLevel` gives the room system the ship context it needs.

When something changes that could affect the nearby room, such as oxygen being added or removed, `requestAtmosphereRescan` asks the room system to check again instead of waiting for its next scan.

## Read room state

For the common checks, `canBreathe` answers whether a player can breathe and `isInPressurizedRoom` checks whether a living entity is in a pressurized room.

When you need the room values, `oxygenAt` returns the moles, partial pressure, volume, seal state, and leak state. `atmosphereAt` wraps the same data in `AtmosphereState` and works with either an entity or a level and position.

That state only contains Astronautics oxygen for now, and uses the configured room temperature constant.

Suit code can read and write stored oxygen with `getStoredOxygen`, `setStoredOxygen`, `extractOxygen`, and `insertOxygen`. `consumeSuitOxygen` and `hasSealedSuit` cover the related checks.

For those calculations, the API exposes `SUIT_CAPACITY`, `MOLES_PER_UNIT`, `BREATHING_MOLES_PER_SECOND`, `TARGET_OXYGEN_PRESSURE_PA`, `GAS_CONSTANT`, `ROOM_TEMPERATURE_K`, and the `OXYGEN` species id.

## Implementing transfer safely

`OxygenTransferRequest` and `OxygenTransferResult` keep providers on the same transfer unit as the room scanner.

Both request and result values are in moles. Report only the oxygen removed from storage, because the room system adds exactly that amount.

Room pressure follows from free volume and oxygen partial pressure. Providers add oxygen to the room; they do not set its pressure directly.

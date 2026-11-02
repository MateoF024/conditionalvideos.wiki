# API Reference

Complete reference for the public API in `org.mateof24.conditionalvideos.api`.

- [`ConditionalVideosAPI`](#conditionalvideosapi) — the static facade (your entry point)
- [`PlayOptions`](#playoptions) — what one playback changes from the condition's file
- [`CustomCondition`](#customcondition) — describes a mod-defined condition
- [`PlaybackListener`](#playbacklistener) — client-side playback callbacks
- [Condition keys](#condition-keys) — the string format every method uses

All methods are **static**. The class is `final` and cannot be instantiated. See **[[Home]]** for the client-vs-server model that governs which methods to call.

---

## `ConditionalVideosAPI`

Fully-qualified: `org.mateof24.conditionalvideos.api.ConditionalVideosAPI`.

### Custom condition registration

#### `void registerCustomCondition(CustomCondition condition)`
Registers a custom condition so it is dispatchable by id and gets a file. `null` is ignored. Registering the same id again replaces the previous entry.

When a world starts, every registered condition without a file gets an **empty `custom/<id>.json`** in the active conditions folder. Existing files are never altered, even when they cannot be parsed. Admins add videos to that file to make it playable.

#### `void registerCustomCondition(String id)`
Convenience overload — equivalent to `registerCustomCondition(new CustomCondition(id))`.

#### `void registerCustomCondition(String id, String displayName, String description)`
Convenience overload — equivalent to `registerCustomCondition(new CustomCondition(id, displayName, description))`.

#### `boolean isCustomConditionRegistered(String id)`
Returns `true` if a custom condition with this id has been registered. Trims the id; `null` returns `false`.

#### `Collection<CustomCondition> registeredCustomConditions()`
Returns an immutable snapshot of all registered custom conditions.

> **When to register:** during your mod's common/init phase. Registration is process-global (an in-memory registry); it is **not** persisted, so re-register on every launch. Files are created when a world starts, so register before a world is loaded.

### Server-side triggering

Call these when you have a `ServerPlayer`. The order is routed to that player's client over the S2C control channel. All are no-ops for `null`/blank arguments.

#### `boolean triggerOnServer(ServerPlayer player, String conditionKey)`
Triggers a condition for a player, **following its file**, the same way the built-in detectors do: exclusions, `conditionDelay` and `repeatableInSameSession`.

- `conditionKey` — a [condition key](#condition-keys), e.g. `firstJoin`, `itemObtained/minecraft:diamond`, `custom/my_event`.
- **Returns** `true` if an order was sent or is waiting for its delay. Returns `false` otherwise (unknown key, no videos, player excluded, or a non-repeatable condition this player already watched in this world).

#### `boolean triggerCustomOnServer(ServerPlayer player, String customId)`
Convenience for `triggerOnServer(player, "custom/" + customId)`. Same rules and return semantics.

#### `boolean playOnServer(ServerPlayer player, String conditionKey, PlayOptions options)`
Plays a condition following its file, changing what [`options`](#playoptions) set for this one playback. `PlayOptions.FILE` behaves like `triggerOnServer`.

- **Returns** `true` if an order was sent or is waiting for its delay.

#### `boolean forcePlayOnServer(ServerPlayer player, String conditionKey)`
Plays a condition right away, **whatever its file says about delay, exclusions or being watched**. Validates that the condition resolves and has at least one video.

- **Returns** `true` if an order was sent (resolved + has videos), `false` otherwise.

#### `void stopOnServer(ServerPlayer player)`
Orders the player's client to stop the current playback and clear its pending queue.

#### `void togglePauseOnServer(ServerPlayer player)`
Orders the player's client to toggle pause/resume on the current video.

> **Watched videos.** `repeatableInSameSession: false` means once per player and world, on servers too. What each player watched is stored in the world data. If a video is already on screen, a triggered one is postponed (it does not cut the current video off).

### Client-side triggering

Call these from a client-only mod or for singleplayer convenience. Each is a **no-op** unless running on the client with an initialized `Minecraft` instance.

#### `void playOnClient(String conditionKey)`
Plays the given condition on the local client, resolving it against the active config. This is a **forced** play: it skips the watched check.

#### `void stopOnClient()`
Stops the current playback on the local client and clears its pending queue.

#### `void togglePauseOnClient()`
Toggles pause/resume on the local client's current video.

### Client-side state queries

Each returns a safe default when not on the client.

#### `boolean isPlaying()`
`true` if a video is currently on screen on this client.

#### `boolean isPaused()`
`true` if a video is playing **and** currently paused.

#### `Optional<String> currentConditionKey()`
The [condition key](#condition-keys) currently playing on this client, if any. Empty when nothing is playing (or for internally-keyed playback with no key).

### Client-side playback events

#### `void addPlaybackListener(PlaybackListener listener)`
Registers a [`PlaybackListener`](#playbacklistener). Listeners are invoked on the client render thread.

#### `void removePlaybackListener(PlaybackListener listener)`
Removes a previously registered listener.

---

## `PlayOptions`

A `record` with what a single playback changes from the condition's file, which otherwise decides everything and is never written. Fully-qualified: `org.mateof24.conditionalvideos.api.PlayOptions`.

```java
public record PlayOptions(Float delaySeconds, Set<String> excludePlayers, Set<String> excludeTeams, boolean excludeOps,
                          boolean forced, boolean ignoreWatched, boolean once, boolean sync)
```

| Component | Meaning |
|---|---|
| `delaySeconds` | Seconds to wait instead of the file's `conditionDelay`; `null` keeps the file's. |
| `excludePlayers` | Names left out on top of the file's exclusions, ignoring case. |
| `excludeTeams` | Teams left out on top of the file's exclusions, exact names. |
| `excludeOps` | Leaves operators out on top of the file's exclusions. |
| `forced` | Plays past every exclusion, except the file's `excludeOps` for an operator. |
| `ignoreWatched` | Plays even if a non-repeatable condition was already watched. |
| `once` | Plays only if not watched yet and counts as watched, even if the condition is repeatable. |
| `sync` | Joins whoever is watching this condition at the point they are; from the start if nobody is. |

`PlayOptions.FILE` changes nothing: everything as the file says, like a natural trigger.

```java
// In 5 seconds, only for players who haven't seen it, and then counted as watched:
ConditionalVideosAPI.playOnServer(player, "custom/my_event",
        new PlayOptions(5f, Set.of(), Set.of(), false, false, false, true, false));
```

---

## `CustomCondition`

A `record` describing a mod-defined condition. Fully-qualified: `org.mateof24.conditionalvideos.api.CustomCondition`.

```java
public record CustomCondition(String id, String displayName, String description)
```

| Component | Meaning |
|---|---|
| `id` | Unique, non-blank identifier. Becomes the key `custom/<id>` and the file `custom/<id>.json`. Trimmed; **throws** `IllegalArgumentException` if blank and `NullPointerException` if `null`. |
| `displayName` | Human-readable name; falls back to `id` when blank. Informational (tooling). |
| `description` | Optional one-line description; never `null` (normalized to empty string when unset). |

**Constructors**

- `new CustomCondition(String id)` — `displayName` and `description` default to `id` / empty.
- `new CustomCondition(String id, String displayName, String description)` — full form.

**Methods**

- `String conditionKey()` — returns `custom/<id>`, the key for this condition.

> A custom condition has **no built-in detector**. Your mod decides when it fires (via the trigger methods), and server admins add videos to its file. The display metadata is purely informational.

---

## `PlaybackListener`

A client-side callback interface for the playback lifecycle. Fully-qualified: `org.mateof24.conditionalvideos.api.PlaybackListener`. Both methods are `default` (no-ops), so implement only what you need.

```java
public interface PlaybackListener {
    default void onPlaybackStarted(String conditionKey) {}
    default void onPlaybackEnded(String conditionKey) {}
}
```

- **`onPlaybackStarted(conditionKey)`** — called when a `VideoPlaybackScreen` opens.
- **`onPlaybackEnded(conditionKey)`** — called when playback ends for **any** reason: natural end, skip-to-close, the skip/close key, playback failure, or a `stop` command/API call.

Notes:

- Invoked on the **client render thread** — keep handlers short and thread-safe; offload heavy work.
- `conditionKey` may be `null` for internally-keyed playback.
- Register via `ConditionalVideosAPI.addPlaybackListener(...)`.

```java
ConditionalVideosAPI.addPlaybackListener(new PlaybackListener() {
    @Override public void onPlaybackEnded(String key) {
        if ("custom/cutscene".equals(key)) {
            // re-enable your HUD, resume music, etc.
        }
    }
});
```

---

## Condition keys

Every trigger/resolve method takes a **condition key** string. Simple conditions use a bare key; keyed conditions use a `type/key` form (split on the **first** `/`, so the key part may itself contain `/` and `:`).

Each condition is a file inside `config/conditionalvideos/conditions/` (singleplayer and LAN host) or `config/conditionalvideos/server-conditions/` (dedicated server):

| Key form | Example | File |
|---|---|---|
| `firstJoin` | `firstJoin` | `firstJoin.json` |
| `playerDeath` | `playerDeath` | `playerDeath.json` |
| `totemUsed` | `totemUsed` | `totemUsed.json` |
| `bedSleep` | `bedSleep` | `bedSleep.json` |
| `entityKilled/<entity>` | `entityKilled/minecraft:warden` | `entityKilled/minecraft/warden.json` |
| `deathByEntity/<entity>` | `deathByEntity/minecraft:creeper` | `deathByEntity/minecraft/creeper.json` |
| `advancement/<id>` | `advancement/minecraft:story/mine_diamond` | `advancementCompleted/minecraft/story/mine_diamond.json` |
| `dimension/<id>` | `dimension/minecraft:the_nether` | `dimensionChanged/minecraft/the_nether.json` |
| `itemObtained/<item>` | `itemObtained/minecraft:diamond` | `itemObtained/minecraft/diamond.json` |
| `itemCrafted/<item>` | `itemCrafted/minecraft:crafting_table` | `itemCrafted/minecraft/crafting_table.json` |
| `recipeUnlocked/<recipe>` | `recipeUnlocked/minecraft:furnace` | `recipeUnlocked/minecraft/furnace.json` |
| `scoreboard/<objective>` | `scoreboard/kills` | `scoreboard/kills.json` |
| `worldPosition/<id>` | `worldPosition/spawn_area` | `worldPosition/spawn_area.json` |
| `custom/<id>` | `custom/my_event` | `custom/my_event.json` |

> ⚠️ **Prefix vs. folder name.** The advancement and dimension keys use the prefixes **`advancement/`** and **`dimension/`**, but their folders are named **`advancementCompleted`** and **`dimensionChanged`**. All other types share the same name in both places.

> **Commands write keys differently.** `/conditionalvideos play` takes the type and the id as separate arguments (`entityKilled minecraft:warden`); the API always takes the single key above.

A key only "resolves" (and therefore plays) if its file exists **with at least one video**. `triggerOnServer`/`forcePlayOnServer` return `false` for keys that don't resolve, so you can use the boolean result to detect "no cinematic configured for this".

---

## Threading & environment summary

| Concern | Behavior |
|---|---|
| Server methods (`*OnServer`) | Call with a valid `ServerPlayer`; safe in singleplayer, LAN and dedicated servers. |
| Client methods (`*OnClient`), state queries | No-op off-client; safe to call from common code. |
| Listeners | Invoked on the client render thread. |
| Custom condition registry | In-memory, process-global, not persisted; re-register each launch. |
| Custom condition files | Created at world start; never overwrite an existing file, even a malformed one. |

See **[Custom Conditions & Examples](Custom-Conditions)** for complete, copy-pasteable integrations.

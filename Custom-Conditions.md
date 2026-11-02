# Custom Conditions & Examples

End-to-end recipes for integrating with ConditionalVideos. Read **[[Home]]** for the client/server model and **[[API-Reference]]** for the full surface first.

All snippets assume you have guarded API access behind a "mod present" check (see [[Home]])

---

## 1. Register and fire a custom condition (server-side)

The most common integration: define a `custom/<id>` cinematic and play it when your own server-side event happens.

**Step 1 — register during init (any side):**

```java
import org.mateof24.conditionalvideos.api.ConditionalVideosAPI;

public final class MyMod {
    public void onInitialize() {
        ConditionalVideosAPI.registerCustomCondition(
                "boss_defeated",            // id  -> key "custom/boss_defeated"
                "Boss Defeated",            // display name (informational)
                "Plays when the raid boss dies"); // description (informational)
    }
}
```

When a world starts, ConditionalVideos creates an empty `custom/boss_defeated.json` in the active conditions folder (only if missing). A server admin fills it in:

```json
{
  "repeatableInSameSession": true,
  "videos": [
    { "source": "videos/boss_outro.mp4", "videoTitle": "&6Victory!" }
  ]
}
```

**Step 2 — fire it for a player when your event happens (server):**

```java
ServerPlayer player = /* the player who landed the killing blow */;

// Follows the condition's file: exclusions, delay and repeatable:
boolean sent = ConditionalVideosAPI.triggerCustomOnServer(player, "boss_defeated");

if (!sent) {
    // The admin didn't add a video, the player is excluded, or this
    // non-repeatable condition was already watched in this world.
}
```

That's it — the cinematic plays on `player`'s client (or queues behind whatever is already playing).

---

## 2. Trigger a built-in condition from your mod

You can also trigger any built-in condition by key — useful to reuse a configured cinematic from your own logic.

```java
// Follow the file (plays once per player and world if it is not repeatable):
ConditionalVideosAPI.triggerOnServer(player, "advancement/minecraft:end/kill_dragon");

// Play it right away, whatever the file says:
ConditionalVideosAPI.forcePlayOnServer(player, "dimension/minecraft:the_end");
```

Remember the prefix difference: advancement/dimension keys use `advancement/...` and `dimension/...`, even though their folders are `advancementCompleted` / `dimensionChanged`. See [API Reference → Condition keys](API-Reference#condition-keys).

---

## 3. Change one playback

`playOnServer` follows the file but lets you change part of it for that one playback, without writing anything.

```java
import org.mateof24.conditionalvideos.api.PlayOptions;

// Join whoever is already watching, at their point in the video:
ConditionalVideosAPI.playOnServer(player, "custom/boss_defeated",
        new PlayOptions(null, Set.of(), Set.of(), false, false, false, false, true));

// As the file says, like triggerOnServer:
ConditionalVideosAPI.playOnServer(player, "custom/boss_defeated", PlayOptions.FILE);
```

See [API Reference → PlayOptions](API-Reference#playoptions) for every option.

---

## 4. Client-only mod / singleplayer convenience

If your mod is client-side (or you just want to play something locally in singleplayer), use the client methods. They are no-ops on a dedicated server, so they are safe to call from shared code.

```java
// Play a configured condition on the local client (forced, skips the watched check):
ConditionalVideosAPI.playOnClient("custom/intro");

// Control the current playback:
ConditionalVideosAPI.togglePauseOnClient();
ConditionalVideosAPI.stopOnClient();
```

> Prefer the server methods when you have a `ServerPlayer` — even in singleplayer the integrated server will route the order back to the local client, keeping behavior identical to multiplayer.

---

## 5. React to playback start/end

Use a `PlaybackListener` to pause your own systems during a cinematic and restore them afterward.

```java
import org.mateof24.conditionalvideos.api.ConditionalVideosAPI;
import org.mateof24.conditionalvideos.api.PlaybackListener;

ConditionalVideosAPI.addPlaybackListener(new PlaybackListener() {
    @Override
    public void onPlaybackStarted(String conditionKey) {
        MyHud.setHidden(true);
    }

    @Override
    public void onPlaybackEnded(String conditionKey) {
        MyHud.setHidden(false);
    }
});
```

- Called on the **client render thread** — keep handlers fast and thread-safe.
- `onPlaybackEnded` fires for every termination path (natural end, skip, close, failure, `stop`).
- `conditionKey` may be `null`.

---

## 6. Query playback state

```java
if (ConditionalVideosAPI.isPlaying()) {
    // a video is on screen on this client
}

if (ConditionalVideosAPI.isPaused()) {
    // ...and it is currently paused
}

ConditionalVideosAPI.currentConditionKey().ifPresent(key -> {
    // e.g. "firstJoin", "custom/boss_defeated"
});
```

All of these are safe on any side (they return `false`/empty off-client).

---

## 7. Stop or pause a player remotely (server)

```java
// Stop the current video and clear that player's pending queue:
ConditionalVideosAPI.stopOnServer(player);

// Toggle pause/resume on that player's current video:
ConditionalVideosAPI.togglePauseOnServer(player);
```

---

## Patterns & gotchas

- **Soft dependency.** Touch `ConditionalVideosAPI` only when the mod is loaded (see [Home](Home#make-it-optional-at-runtime)). Keep API calls in a separate class so the classloader doesn't fail if the mod is absent.
- **Register early, every launch.** The custom-condition registry is in-memory and not persisted. Register during init so the file can be created when a world starts.
- **Your condition's file is the admin's.** The mod only creates a **missing** `custom/<id>.json`, adds the options it doesn't show yet, never changes a written value, and leaves a broken file alone.
- **A key must have videos to play.** `triggerOnServer` / `forcePlayOnServer` return `false` if the resolved condition has no videos — a clean way to detect "no cinematic configured".
- **The queue is respected.** Triggers never cut off a video already on screen; they are postponed and played in order. Use `stopOnServer`/`stopOnClient` if you genuinely need to interrupt (it also clears the queue).
- **`firstJoin` wins the start.** During world load, `firstJoin` is guaranteed to play before any other condition; anything you trigger early is queued behind it.

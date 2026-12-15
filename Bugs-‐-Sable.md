# Bugfixes / general reliability updates
(KEEP all checked bullet points here, in case we find some edge cases under which these still occur)
- [X] Sable causes players to lose the sublevel if they long out and the sublevel is going fast
- [X] Foolproof the dimension change system so players can never lose their ship 
- [X] Fix a bug when entering the planet, the player loses their ship
- [X] Fix a bug when logging back into a world mid-flight, the world crashes
- [X] Player sometimes loses ship with relogin on universe dimension
- [X] Force load ticket generation
- [X] Sometimes we STILL lose the ship when relogging in


## Why Sable Can Lose a Sublevel on Relog (Fast-Moving Ship)

### Summary

There are a couple of different causes (speed makes some of them show up):

1. **The ship's save data is loaded by its world location (main "fast ship" case).**
   - Sable saves a sublevel's position/velocity in world space.
   - When the server restarts (log out/in singleplayer), it only loads sublevel save data for world chunks that get loaded.
   - On rejoin, the player on the ship spawns in Sable's far-away plot area, so the game loads plot-area chunks — not the ship's actual world location.
   - If the ship was moving fast, it may have traveled far away before logout, so its world location isn't in a loaded chunk on restart. Sable never loads that sublevel, so it appears "lost".

2. **Sable used to delete ships outside a Y range (hard loss).**
   - Sable removed sublevels if they went below Y -10000 or above Y 100000.
   - A fast/upward-moving ship can hit that limit (and it keeps 90% of its velocity on load by default), so it could be removed.
   - This one is now mitigated by the Y-bounds mixin we added.

3. **Tracking/sync bug (looks like "lost ship", not actually deleted).**
   - Sable decides whether to send a ship to a player by distance between the player's position and the ship's world position.
   - A player standing on the ship is stored in plot-space (far-away coordinates), so Sable thinks they're too far away and doesn't sync the ship.
   - Speed isn't the root cause here, but it makes the desync more noticeable. The drop-guard and tracking mixins address this.

### Why Rejoin Doesn't Reattach

On relog, Sable doesn't restore a saved "this player was aboard this sublevel" link. It re-checks from current positions: "should this player be tracking this sublevel right now?"

The problem is how it checks: it compares the player's saved plot-space position to the ship's world position, gets a huge distance, and says "no" — so it never re-syncs/re-links the player to that ship.

Sable doesn't keep a persistent record of player-to-sublevel relationships, so if we log in again, we may not be on the sublevel anymore and aren't added to it as a passenger.

```java
package dev.ryanhcode.sable.sublevel.system;
public class SubLevelTrackingSystem implements SubLevelObserver {
  private boolean shouldLoad(final Player player, final Vector3dc entityPosition) {
        final double trackingRange = SableConfig.SUB_LEVEL_TRACKING_RANGE.getAsDouble();
        return entityPosition.distanceSquared(player.getX(), player.getY(), player.getZ()) < trackingRange * trackingRange;
    }
}
```

- `entityPosition` is the sub-level's world-space location — specifically `subLevel.logicalPose().position()` (the ship/sub-level's current position in the world).
- It means: "Is this player close enough to this ship's world position to need it synced?"
- Close enough (within 320 blocks by default) -> Sable tracks/sends that sub-level to the player.
- Too far -> Sable doesn't track it (or stops tracking it).

This code tells us if we should load the player onto the sublevel. If we set this to true, we fix the bug ~90% of the time; the remaining issue is most likely due to cause #1.

If `shouldLoad` always returns true, then for every player Sable would think they should track every loaded sub-level in that level:

- Relog/aboard case: yes, likely fixed (Sable would keep/send sync).
- Side effects: Sable would send full sync/chunk data for all loaded sub-levels to all players, keep them tracked, and never drop tracking based on distance. Unnecessary network/load, expensive with multiple ships/players.
- Scope: this method is the tracking decision for all sub-levels, not just the one the player was aboard.

Increasing the check radius for fast ships would also be a poor fix: "always yes if fast" would make every fast ship sync to every player in the level, even players who were never on it.

## Tracking Bug in Universe Dimension

### Goal

Fix the remaining universe-dimension relog race where the ship is still loaded but the player is detached anyway. Keep the existing targeted server-tracking/client-attach fix; add a safe server-side fallback for Sable move packets during the reattach window.

### Why This Happens (from Sable reference)

- `other/reference/sable/common/src/main/java/dev/ryanhcode/sable/sublevel/system/SubLevelTrackingSystem.java` only tracks/syncs by `shouldLoad` (distance check) and sends full sync when a player enters tracking.
- `other/reference/sable/common/src/main/java/dev/ryanhcode/sable/mixin/entity/entities_stick_sublevels/player/ServerboundMovePlayerPacketMixin.java` (`sable$handle`) resolves `subLevel = getContaining(level, x,z)` from the incoming packet coords and then **unconditionally** sets tracking to that result (or clears/snaps when in-bounds but no sublevel). It does not know about Interstellar's persisted aboard UUID.
- On relog the client isn't attached yet, so it sends world-space coords. In the universe dimension the fast-moving ship is no longer at those saved coords, so `getContaining` returns `null` and the move-packet mixin clears the tracking we just restored in `SubLevelTrackingSystemMixin.sendFullSync`. Planet dimensions usually avoid this because the ship hasn't moved far, so saved coords still resolve to the same plot.

### Proposed Plan

1. **Make aboard-UUID restore state explicit (safe, transient)**
   - `src/main/java/com/lightning/interstellar/accessor/InterstellarPlayer.java`
   - `src/main/java/com/lightning/interstellar/mixin/entity/PlayerMixin.java`
   - Add transient restore state (e.g. `aboardRestorePending` + optional tick/age counter), not persisted as "pending" except via the existing aboard UUID load.
   - On `readAdditionalSaveData`: if `interstellar_aboard_sublevel` is present, set pending=true and reset counter.
   - Keep `interstellar$getAboardSubLevelId()` as the persisted target.

2. **Fix sticky UUID / distinguish relog-restore from real disembark**
   - `src/main/java/com/lightning/interstellar/mixin/sable/ServerPlayerAboardSubLevelMixin.java`
   - Tick rule:
     - tracking present & not removed => store UUID, clear pending.
     - tracking absent & pending => keep UUID (restore window), increment timeout; clear UUID+pending after timeout (ship missing/gone).
     - tracking absent & not pending => clear UUID (real disembark).
   - Prevents the move-packet fallback from permanently trapping players after a legitimate disembark.

3. **Add server move-packet fallback (main universe fix)**
   - New mixin: `src/main/java/com/lightning/interstellar/mixin/sable/ServerboundMovePlayerPacketAboardMixin.java` (registered in `src/main/resources/interstellar.mixins.json`).
   - Target `net.minecraft.network.protocol.game.ServerboundMovePlayerPacket`, inject around `sable$handle(ServerPlayer)`.
   - After Sable handling, only when player has pending aboard restore (or persisted aboard UUID in restore window), resolved tracking is null/wrong, and aboard sublevel is loaded in the same level and not removed:
     - treat incoming packet coords as world-space (the case Sable left untransformed),
     - compute local = `aboardSubLevel.logicalPose().transformPositionInverse(packetPos)`,
     - verify local is inside/valid for that sublevel plot bounds,
     - restore `EntityMovementExtension` tracking/lastTrackingId to aboard sublevel,
     - rewrite packet x/y/z to `aboardSubLevel.logicalPose().transformPosition(local)` (same local offset, current ship pose) so server-side move handling keeps the player with the ship.
   - Do nothing for normal non-aboard players, normal attached local-space packets (Sable already resolves them), or legitimate no-sublevel cases outside the restore window.

4. **Keep/tighten existing restore points**
   - `src/main/java/com/lightning/interstellar/mixin/sable/SubLevelTrackingSystemMixin.java`
   - Keep current `shouldLoad` + `sendFullSync` tail hook (server attach + creative-flight disable + `AboardSubLevelAttachPacket`).
   - Also clear pending-restore there when attach is applied.
   - Consider reasserting server attachment in the `shouldLoad`/tracking path only for the matching aboard sublevel (not globally) if needed after testing.

5. **Client side (minimal, already mostly done)**
   - Keep `src/main/java/com/lightning/interstellar/network/packet/AboardSubLevelAttachPacket.java` and `src/main/java/com/lightning/interstellar/mixin/sable/ClientLocalPlayerAboardAttachMixin.java`.
   - Optional hardening only if testing shows race: clear pending attach on disconnect/level change, or apply when start-tracking packet is handled for the pending UUID.

6. **Universe ticket hack (test-only)**
   - `src/main/java/com/lightning/interstellar/mixin/sable/ServerSubLevelContainerTicketMixin.java` currently force-adds `COMMAND_FORCED` for all universe sublevels every tick. Keep only for testing; if persistence is confirmed, replace with a scoped ticket lifecycle (ship/sublevel creation => add ticket; intentional removal => remove ticket) to avoid leaking force-loaded sublevels.

### Validation (when implementing)

- `./gradlew compileJava --console=plain`
- Manual matrix:
  - universe: relog while seated on fast-moving ship (repro from report), ship still loaded => player reattaches.
  - universe: relog while standing/stationary aboard.
  - planet dimension: no regression.
  - normal disembark (leave ship) then relog => player is not pulled back.
  - ship actually gone/unloaded + timeout => UUID/pending state clears, no permanent lock.
- Confirm no repeated network spam (ticket add is idempotent; packet sent only on full sync / needed cases).

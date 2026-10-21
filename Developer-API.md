# Developer API

Use the API when another plugin needs to read or change a player's newbie protection state.

## Adding the jar

osNewbie is not open source, so there is no public repository to pull the API from. The API classes are
shipped inside the plugin jar itself, so you point your build at the jar you already downloaded.

1. Download the osNewbie jar.
2. Put it somewhere in your project, for example `libs/osNewbie-1.9.3.jar`.
3. Reference that path from your build file.

### Maven

Install the jar into your local repository once:

```bash
mvn install:install-file -Dfile=libs/osNewbie-1.9.3.jar -DgroupId=dev.originstudios -DartifactId=osNewbie -Dversion=1.9.3 -Dpackaging=jar
```

Then declare it like any other dependency:

```xml
<dependency>
    <groupId>dev.originstudios</groupId>
    <artifactId>osNewbie</artifactId>
    <version>1.9.3</version>
    <scope>provided</scope>
</dependency>
```

Repeat the install step whenever you move to a new osNewbie version.

### Gradle

```groovy
dependencies {
    compileOnly files("libs/osNewbie-1.9.3.jar")
}
```

`provided` and `compileOnly` both keep osNewbie out of your own jar, which is what you want: the plugin
is already on the server at runtime.

## Plugin descriptor

Declare osNewbie in your `plugin.yml` so your plugin loads after it:

```yaml
depend:
  - osNewbie
```

Use `softdepend` instead if your plugin should still load when osNewbie is missing. In that case check
that the plugin is enabled before you touch the API, as shown below.

## Accessing the manager

```java
import dev.originstudios.osNewbie.API.INewbieManager;
import dev.originstudios.osNewbie.API.NewbieAPI;
import org.bukkit.entity.Player;

INewbieManager manager = NewbieAPI.getProvider();

if (manager.isNewbie(player)) {
    long secondsLeft = manager.getNewbieTimeLeft(player);
}
```

`getProvider()` never returns `null`. Until osNewbie has enabled, and again after it has disabled, it
throws `IllegalStateException` instead, so a null check will not protect you. Fetch the manager when
you need it rather than caching it in a field, and if your plugin can run while osNewbie is absent,
check the plugin first:

```java
if (!Bukkit.getPluginManager().isPluginEnabled("osNewbie")) {
    return;
}
INewbieManager manager = NewbieAPI.getProvider();
```

With `depend` in your `plugin.yml` this cannot happen during normal operation, since your plugin only
loads after osNewbie is enabled.

## Protection state

```java
boolean protectedNow = manager.isNewbie(player);
long secondsLeft = manager.getNewbieTimeLeft(player);

manager.setNewbieTime(player, 3600);
manager.removeNewbieProtection(player);
```

| Method | Description |
| --- | --- |
| `isNewbie` | Whether the player currently has active protection. |
| `getNewbieTimeLeft` | Remaining protection in seconds. |
| `setNewbieTime` | Sets remaining protection in seconds. |
| `removeNewbieProtection` | Ends protection immediately. |

## Timers

```java
manager.pauseNewbieTimer(player);
manager.resumeNewbieTimer(player);

boolean paused = manager.isNewbieTimerPaused(player);
long stored = manager.getPausedNewbieTime(playerId);
```

| Method | Description |
| --- | --- |
| `pauseNewbieTimer` | Pauses an active timer. `false` when the player has no protection, is already paused, or has no time left. |
| `resumeNewbieTimer` | Resumes a paused timer. `false` when the player was not paused. |
| `isNewbieTimerPaused` | Whether the timer is currently paused. |
| `getPausedNewbieTime` | Seconds stored while paused. Takes a `UUID`, with no `Player` overload. |

Pausing applies to time-based protection. Block-based protection has no timer to pause.

## Block progress

```java
int broken = manager.getBlocksBroken(player);
manager.setBlocksBroken(player, broken + 1);
```

| Method | Description |
| --- | --- |
| `getBlocksBroken` | Blocks the player has broken. |
| `setBlocksBroken` | Overwrites the stored block progress. |

> `getBlocksPlaced` and `setBlocksPlaced` were removed in 1.9.3 along with block-place tracking.
> Remove any calls to them before updating.

## Restrictions

```java
manager.addBlockedWorld("world_the_end");
manager.removeBlockedWorld("world_the_end");
boolean blocked = manager.isWorldBlocked("world_the_end");
List<String> worlds = manager.getBlockedWorlds();

manager.addBlockedRegion("spawn");
manager.removeBlockedRegion("spawn");
boolean regionBlocked = manager.isRegionBlocked("spawn");
List<String> regions = manager.getBlockedRegions();
```

These write straight into `config.yml` and refresh the listener caches, so a change takes effect
immediately and survives a restart. You do not need to reload the plugin afterwards.

## Overloads

Most player-state methods take either a `Player` or a `UUID`:

```java
manager.isNewbie(player);
manager.isNewbie(playerId);
```

### Offline players

The `UUID` overloads accept any UUID, but what they can answer differs by method.

| Method | Reads from | Offline result |
| --- | --- | --- |
| `getBlocksBroken` | The database | Correct for any player |
| `isNewbie`, `getNewbieTimeLeft`, the timer methods | Memory | Only for players who joined since the last server start |

Protection state is held in memory. A player's entry is loaded when they join and stays there after
they leave, so these methods keep answering for someone who logged off during the same uptime. For a
player who has not joined since the server started there is no entry, and you get `false` or `0` even
when the database still holds protection time for them.

Treat those methods as questions about players the server has seen this session.

## Events

All events live in `dev.originstudios.osNewbie.API.Events`.

| Event | Fired when | Getters besides `getPlayer()` |
| --- | --- | --- |
| `NewbieJoinEvent` | A player joins with the newbie protection flow. | `getProtectionTime()` |
| `NewbieLeaveEvent` | A protected player leaves. | `getRemainingTime()` |
| `NewbieExpireEvent` | Protection expires. | none |
| `NewbieTimerPauseEvent` | A protection timer is paused. | `getPausedTime()` |
| `NewbieTimerResumeEvent` | A protection timer resumes. | `getRemainingTime()` |

```java
@EventHandler
public void onNewbieExpire(NewbieExpireEvent event) {
    Player player = event.getPlayer();
    player.sendMessage("Your protection has ended.");
}
```

None of these are cancellable. They report what already happened, so listening to them cannot stop
protection being given, paused, or removed. Use the manager methods when you need to change state.

All the time values are in seconds.

## Threading

Call the API from the main thread. `NewbieAPI.getProvider()` itself is safe anywhere, but the manager
touches Bukkit state, so schedule back onto the main thread (or the entity's region scheduler on Folia)
before using it from async code.

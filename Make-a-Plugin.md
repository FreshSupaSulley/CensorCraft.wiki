# Prerequisites
You need to have ≥ JDK 21 installed and be able to create Minecraft Forge mods. **I recommend using the [API template](https://github.com/FreshSupaSulley/CensorCraft-API-Template) to get yourself started**. You'll need to add the **CensorCraft API** library as a dependency (found in the [releases](https://github.com/FreshSupaSulley/CensorCraft/releases) of this repo, may take some scrolling), along with the simple voice chat and CensorCraft mods as runtime dependencies.

# What can a plugin do?
A CensorCraft plugin is a Forge mod that uses the CensorCraft API. Plugins can define custom punishments and hook into CensorCraft events! Plugins can be sided if your functionality is server or client specific (most of the time, they'll be server-sided and you'll only need to install it on the server).

## Registering
To register custom punishments and events, you'll use the `register` method which is inherited from `CensorCraftPlugin` interface. Any punishments you register will appear in the server config file just like the built-in punishments, allowing server admins to configure it to their liking with parameters you define.

The plugin template defines an example punishment that depletes your hunger bar, which ends up looking like this in the server config file:

```toml
[[hunger]]
	enable = true
	# List of punishment-specific forbidden words and phrases (case-insensitive)
	taboo = [""]
	# Global taboos don't trigger this punishment
	ignore_global_taboos = false
	# The amount of food exhaustion to inflict onto the player
	exhaustion = 500
```

Notice that the `exhaustion` parameter is unique to this punishment. When your custom punishment is called to punish a player, you'll be able to retrieve these values set by the server admin as inputs.

### Client-side punishments
Usually, you just need the `ServerLevel` Minecraft object for everything punishment-related. However, if your punishment requires you to run code on the client instead of the server, you can implement `punishClientSide()` (this is how the *Crash* punishment works).

# Getting started
CensorCraft plugins work *very* similarly to simple voice chat plugins: you'll need to create a class that implements `CensorCraftPlugin` with an `@ForgeCensorCraftPlugin` and a **default no-arg constructor**:

```java
@ForgeCensorCraftPlugin
public class MyCCPlugin implements CensorCraftPlugin {
	
	// Constructor must take no args!
	public MyCCPlugin()
	{
	}
	
	// magic method to hook into CensorCraft events and register punishments
	@Override
	public void register(PluginRegistration registration)
	{
		// Register events
		registration.registerEvent(ServerConfigEvent.class, this::onServerConfig);
		registration.registerEvent(ReceiveTranscription.class, this::onReceiveTranscription);
		// Register punishments
		registration.registerPunishment(HungerPunishment.class);
	}
```

`HungerPunishment.class`:

```java
public class HungerPunishment extends Punishment {
	
	@Override
	public String getName()
	{
		return "hunger";
	}
	
	@Override
	protected void buildConfig()
	{
		define("exhaustion", 500, "The amount of food exhaustion to inflict onto the player");
	}
	
	@Override
	public void punish(Object serverPlayer)
	{
		// It's definitely smarter to check if config.get("exhaustion") is null instead of assuming it's not
		((ServerPlayer) serverPlayer).causeFoodExhaustion(((Number) config.get("exhaustion")).floatValue());
	}
}
```

## Events
Here's *some* events you can hook into. Most (but not all) events are cancellable, and you can check with the inherited `isCancellable` getters. The Javadoc for each event has more in-depth descriptions as well.

| Event | Side | Description |
| --- | --- | --- |
| ServerConfigEvent | Server | The server is setting up its config file. This is the earliest event you can hook into that lets you access the `CensorCraftServerAPI`. |
| PunishEvent | Server | The server is punishing a player. |
| ClientPunishEvent | Client | The client received a packet containing the punishments they triggered and is about to execute client-side punishments. |
| SendTranscriptionEvent | Client | The client is sending a packet containing their transcription results to the server. |

You can find all events in the source code the API (I'm too lazy to write them all out. If this gets any interest, I'll improve the documentation).

# Testing
On macOS, you may experience issues testing this mod in the IDE because simple voice chat is unable to capture your microphone input due to permission issues. This is namely an issue on Eclipse. I recommend either switching to IntelliJ IDEA, or build the jar file for your mod and test it in CurseForge directly (you should be doing this anyways before you release it).

# Publishing
When your plugin is battle-tested and works as expected, you're ready to publish it! Run `./gradlew build` to generate your mod to build/libs and you're good to publish it (you probably already know that). If you decide to distribute it through CurseForge, make sure to add CensorCraft as a mod dependency.

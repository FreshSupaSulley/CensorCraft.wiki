# Prerequisites
You need to have JDK 21 installed and be able to create Minecraft Forge mods. I recommend cloning the [API template](https://github.com/FreshSupaSulley/CensorCraft-API-Template) or referring to it as a resource. You'll need to add CensorCraft API as a dependency along with simple voice chat and CensorCraft as runtime dependencies (refer to the template `build.gradle` file).

# What can a plugin do?
CensorCraft allows you to add custom punishments! You'll be able to hook into a configuration event to register your punishments, and they'll appear in the server config file (just like the built-in punishments), allowing server admins to configure it to their liking with parameters you define.

# Getting started
CensorCraft plugins work *very* similarly to simple voice chat plugins. You'll need to create a class that implements `CensorCraftPlugin` with `@ForgeCensorCraftPlugin` a **default no-arg constructor**:

```java
@ForgeCensorCraftPlugin
public class MyCCPlugin implements CensorCraftPlugin {
	
	// Constructor must take no args!
	public MyCCPlugin()
	{
	}
	
	@Override
	public void registerEvents(EventRegistration registration)
	{
		registration.registerEvent(ServerConfigEvent.class, this::onServerConfig);
	}
```

You'll use `registerEvents` to hook into the mod.

## Events
Here's the list of events you can hook into. Note that some (but not all) events are cancellable. The javadoc for each event has more in-depth descriptions.

| Event | Side | Description |
| --- | --- | --- |
| ServerConfigEvent | Server | Use this to register your own punishments. |
| PunishEvent | Server | The server is about to punish a player. |
| ClientAcknowledgePunish | Client | The client received a packet containing the punishments they triggered. |

# Testing
On macOS, you may have trouble testing this mod in the IDE (shoutout to my Eclipse users) with a gradle task like `runClient` due to permission issues, where simple voice chat is unable to pick up your microphone input. If that's the case, a good alternative approach would be to build the jar file for your mod and test it in CurseForge.
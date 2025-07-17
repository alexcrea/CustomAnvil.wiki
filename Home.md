## Plugin installation and configuration
Just drop the [plugin jar](https://github.com/alexcrea/CustomAnvil/releases/latest) to `/plugin` on a spigot or fork of spigot, restart, and it should work.

Plugin configuration guide will come later in this wiki (not the priority). Preferably, use `/configanvil` to configure the plugin.

## Custom enchantment plugin developers
If you like to make your custom enchantment plugin compatible with Custom Anvil, the rest of the documentation will help you with that.

Here are the general step to make your plugin compatible with Custom Anvil:
* Add CustomAnvil as softdepend or depend 
* On startup, if CustomAnvil is present, listen to the necessary event.
* On event trigger, [Register Enchantments](https://github.com/alexcrea/CustomAnvil/wiki/Register-Enchantments), [Material Group](https://github.com/alexcrea/CustomAnvil/wiki/Material-Group) and [Enchantment Conflict](https://github.com/alexcrea/CustomAnvil/wiki/Conflict-Group).
* (Optional) Also [register bulk operation](https://github.com/alexcrea/CustomAnvil/wiki/Register-Bulk-Operations) for optimization if possible.

You can also register Custom anvil recipe if you like to.

## Add custom anvil as dependency
Custom Anvil is available on Maven Central. You can check the lastest version [here](https://central.sonatype.com/artifact/xyz.alexcrea/CustomAnvil)

Make sure `mavenCentral()` is present in your Gradle repositories

### Maven dependency

```xml
<dependency>
    <groupId>xyz.alexcrea</groupId>
    <artifactId>CustomAnvil</artifactId>
    <version>1.13.1-2</version>
</dependency>
```

***


### Gradle dependency (Groovy)
```groovy
dependencies {
    compileOnly 'xyz.alexcrea:CustomAnvil:1.13.1-2'
}
```
for easy copy paste:
```groovy
compileOnly 'xyz.alexcrea:CustomAnvil:1.13.1-2'
```

***

### Gradle dependency (Kotlin)
```kotlin
dependencies {
    compileOnly("xyz.alexcrea:CustomAnvil:1.13.1-2")
}
```
for easy copy paste:
```kotlin
compileOnly("xyz.alexcrea:CustomAnvil:1.13.1-2")
```

## Complementary information

Right now, documentation is incomplete and more page will be provided later.

The API is also incomplete and is missing unit repair. \
Current version may recreate object if deleted by user (fixed on next version).

## Did not understand something ? Encountered an issue ? Want to suggest an improvement for the API ? 
Join [the discord](https://discord.gg/KHUNsUfRYJ) server for quick support.
This page is for working with Where Is It, either in contributing to the mod or making a plugin.

# Set Up

These examples are for a Kotlin buildscript, though a Groovy one should be similar enough.

In your `repositories` block:

```kotlin
maven {
    name = "JackFredMaven"
    url = URI("https://maven.jackf.red/releases/")
    content {
        includeGroupByRegex("red.jackf.*")
    }
}
```

In your `dependencies` block; replace VERSION with the latest, **removing the `v` at the start**.

Latest: ![GitHub tag (with filter)](https://img.shields.io/github/v/tag/JackFred2/WhereIsIt?label=remove%20the%20'v'!)

```kotlin
dependencies {
    modImplementation("red.jackf:whereisit:VERSION")
}
```

You may want to replace it with a property reference, and place the version in your `gradle.properties`:

```kotlin
// buildscript
dependencies {
    modImplementation("red.jackf:whereisit:${properties["whereisit_version"]}")
}
```

```properties
# gradle.properties
whereisit_version=2.1.1+1.20.2
```

# Where do I start?

(click the image to open in a new tab, no idea why it's blurry)

[![A 'wiring diagram' for the mod, showing what to use depending on what you want to do](https://raw.githubusercontent.com/JackFred2/WhereIsIt/1.20.2/images/wiring%20diagram.drawio.svg)](https://raw.githubusercontent.com/JackFred2/WhereIsIt/1.20.2/images/wiring%20diagram.drawio.svg)

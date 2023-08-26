This page is for working with Where Is It, either in contributing to the mod or making a plugin.

# Set Up

## Authenticating to GitHub Package Registry

See the official documentation: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry#authenticating-to-github-packages

For a quick guide, see [this gist](https://gist.github.com/JackFred2/4da268bad881db41200c0ebcdab2ff09).

## Adding Where Is It as a dependency

These examples are for a Kotlin buildscript, though a Groovy one should be similar enough.

In your `repositories` block:

```kotlin
maven {
    name = "GitHubPackages: Where Is It"
    url = URI("https://maven.pkg.github.com/JackFred2/WhereIsIt")
    content {
        includeGroup("red.jackf")
    }
    credentials {
        username = properties["gpr.user"]?.toString() ?: System.getenv("GITHUB_ACTOR")
        password = properties["gpr.key"]?.toString() ?: System.getenv("GITHUB_TOKEN")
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
whereisit_version=2.0.20
```

# Where do I start?

(click the image to open in a new tab, no idea why it's blurry)

[![A 'wiring diagram' for the mod, showing what to use depending on what you want to do](https://raw.githubusercontent.com/JackFred2/WhereIsIt/master/images/wiring%20diagram.drawio.svg)](https://raw.githubusercontent.com/JackFred2/WhereIsIt/master/images/wiring%20diagram.drawio.svg)

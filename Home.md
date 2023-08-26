# Where Is It

A Minecraft mod to find items nearby.

## Users

### Install

1. Download and install from the [Modrinth](https://modrinth.com/mod/where-is-it), [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/where-is-it), or [GitHub release](https://github.com/JackFred2/WhereIsIt/releases). 
2. Download and install [Fabric API](https://modrinth.com/mod/fabric-api) (or [it's Quilt version](https://modrinth.com/mod/qsl), if running there).
3. Download and install [YACL](https://modrinth.com/mod/yacl).

### Ingame

There are 4 main ways of using Where Is It:

- In your inventory, or in a container, hover over an item and press Y (default) to search for the item.
- In your favourite recipe viewer (EMI/REI/JEI), hover over an item and press Y to search for that item.
  - To search for an enchantment on any item, hover over an enchanted book. To filter by level, hold shift.
  - To search for a potion effect, hover over any potion or tipped arrow.
  - Searching a recipe tag ingredient will search for any item in that tag; this is supported for EMI, REI, JEI and the vanilla recipe book.
  - Special support is added for favourites (usually on the left side of the screen); add an item to search for that item's name, enchantments and potion effects.
- Outside of your inventory, press the search keybind to search for what is in your hand.
- Use the command (by default `/whereis`).

### Configuration

You can edit the config in-game using [Mod Menu](https://modrinth.com/mod/modmenu), or in your Minecraft's `config/whereisit.json` file (not recommended).

## Developers

See [Development](development)
# Blockly Loot Table

A Java plugin for MCreator 2026.3 that adds a **Blockly Loot Table** mod element.
The element builds `pools -> entries -> conditions` visually and writes standard
Minecraft loot table JSON. It does not generate Java code and it does not modify
MCreator's native loot table element or the generator templates of other
plugins.

The editor chrome, source-dependency labels, pool branch labels and the potion
item-type dropdown follow the active MCreator language (English and Simplified
Chinese).

## Requirements

- MCreator 2026.3 (Java plugin support enabled).
- Java 25 at build time; the runtime JDK comes from MCreator.
- The Gradle wrapper of this project (Gradle 9.9.3) for building.

Use a standalone JDK 25 installation as `JAVA_HOME`. Gradle 9.9 checks that the
project folder is writable, and a JDK launched from inside another application
can fail that check even when the folder is writable from a shell.

## Supported generators

Definitions are bundled for these generator folder names:

- NeoForge 1.20.1, 1.20.4, 1.20.6, 1.21.1, 1.21.4, 1.21.8, 1.21.10, 1.21.11,
  26.2, 26.3
- Forge 1.12.2, 1.16.5, 1.17.1, 1.18.2, 1.19.2, 1.19.4, 1.20.1, 1.20.4, 1.20.6,
  1.21.1, 1.21.8, 26.3
- Fabric 1.20.1, 1.20.4, 1.21.1, 1.21.8, 1.21.11, 26.1.2, 26.2, 26.3
- Data Pack 1.16.x, 1.17.x, 1.18.x, 1.19.2, 1.19.4, 1.20.1, 1.20.4, 1.20.6,
  1.21.1, 1.21.4, 1.21.8, 1.21.10, 26.2.x, 26.3.x

MCreator 2026.3 bundles the 1.21.1, 1.21.10 and 26.3.x generators plus Fabric
1.21.1. The other folders are already in place so that a workspace works as soon
as the matching generator plugin is installed.

Generators from 1.21 on write to `data/<namespace>/loot_table/`; older
generators write to `data/<namespace>/loot_tables/`. The older generators use
version-gated fields: 1.16 has no `set_enchantments` or score provider, 1.18
adds `set_contents` with `type`, 1.19 renames the location `feature` key to
`structure`, and 1.19.4 replaces the old damage booleans with damage tags.
Nested loot-table entries use `name` before 1.21 and `value` from 1.21.

### Minecraft 26.2 and newer loot table schema

26.2 renamed the condition and function keys of a loot table file. The plugin
detects the generator Minecraft version and switches the writer:

- Pool and entry conditions are written as a single `condition` object instead
  of a `conditions` array. Several conditions combine into one
  `minecraft:any_of` term list.
- Condition and function type keys are `type`; the old `condition` and
  `function` keys are gone.
- Entries write `modifier` instead of `functions`.
- Block-state conditions are written as `minecraft:match_block` with `blocks`
  and `state` instead of `minecraft:block_state_property` with `block` and
  `properties`.
- A main-hand check for shears becomes the built-in
  `minecraft:tool/can_shear` condition, and a main-hand check for Silk Touch
  becomes `minecraft:tool/can_silk_touch`. Other tool predicates stay
  `minecraft:match_tool`.

Generators from 1.21.5 to 1.21.11 and 26.1.x keep the earlier schema; the switch
starts at 26.2. It is based on the generator Minecraft version, so a new 26.x
generator works as soon as its definition folder exists.

## Install

1. Enable **Java plugins** in MCreator Preferences.
2. Close MCreator.
3. Copy `blockly_loot_table-2026.3.zip` into the MCreator 2026.3 `plugins`
   folder.
4. Start MCreator and create a **Blockly Loot Table** mod element in a Java
   generator workspace.

## Build

```bat
set JAVA_HOME=<path-to-jdk-25>
gradlew.bat build
```

The archive is written to `build/libs/blockly_loot_table-2026.3.zip`. The file
name is fixed; the version and build number are injected into `plugin.json` from
`version.properties`.

`gradlew.bat selfCheck` runs the headless parser and JSON smoke test.

## Usage

1. Choose `Block`, `Entity` or `Chest`.
2. Select the target: a block icon selector for Block tables, MCreator's native
   entity selector for Entity tables, and a searchable localized list of the
   standard chest and structure paths for Chest tables.
3. The path is generated as
   `<target namespace>:<blocks|entities|chests>/<target path>`. Check **Manual
   path** to enter a path yourself; uncheck it to restore the automatic path.
   Manual block paths also drive **Provided blockstate**.
4. Build the pool, entry and condition structure below the fixed start block.
5. Save. Invalid condition scopes are marked in the editor, listed in the
   compile notes and block generation.

The start block is hidden from the toolbox and cannot be deleted; each table has
exactly one start block.

Every condition block is an A-type value block in the condition green, and a
pool or entry condition socket accepts one condition value. `All conditions`,
`Any condition` and `Not` combine values and live at the root of the
**Conditions** category. Same-level location checks merge into one
`minecraft:location_check` predicate, and same-level item checks merge into one
`match_tool` or `entity_properties.equipment.mainhand` predicate.

Context dependencies are shown bold and colour-coded in the editor header:

- Block: `blockstate`, target entity (player breaker only), source entity,
  world
- Entity: entity, source entity, world, provided damage source
- Chest: looter (optional), world; no tool, block-state or explosion-radius
  parameter

`Random chance` lives in **Logic**, item producers in **Item components**, and
the `apply_bonus`, `enchanted_count_increase` and `limit_count` functions in
**Functions**.

## Configuration and network behavior

The plugin stores no settings and has no configuration screen. It performs no
network access at runtime and sends no telemetry.

The build downloads the Gradle 9.9.3 distribution from the public
`services.gradle.org` URL on the first run and resolves compile dependencies
from the local `libs` folder. After the first successful build the distribution
is served from the local Gradle cache. To build without network access, place
the matching Gradle distribution zip in the Gradle user home before running the
wrapper.

## Known limitations

- The condition set covers the blocks listed in the toolbox; there is no free
  form JSON editor.
- Item entries take concrete items only. Item tags are skipped with a warning.
- Enchantment options use the 1.21 enchantment registry lists and do not filter
  by per-item compatibility.
- Nested loot-table entries in a Block table are evaluated against the breaking
  player (`this`), so an entity-specific nested table can be skipped when the
  player entity is absent.
- The plugin cannot detect a circular loot table reference across files; the
  warning is advisory.
- Chest tables have no tool or block-state parameter, so match-tool and
  block-dependent conditions are rejected.
- Definition folders are shipped for the generator names listed above. A new
  generator name that is not in that list writes the right schema as soon as a
  definition folder of that name is added.
- Tables written for 26.2 and newer cannot be read back by a 1.21.x or 26.1.x
  generator workspace: the modifier and singular condition keys are not part of
  the older schema.

## License and source

The plugin source is licensed under CC BY-NC 4.0; see `LICENSE`.

`libs/mcreator-api-2026.3.jar` is compile-only and never packaged or loaded at
runtime; MCreator provides the real classes. MCreator is licensed under GPLv3,
see `libs/MCreator-LICENSE.txt`. Gson is used under Apache-2.0.

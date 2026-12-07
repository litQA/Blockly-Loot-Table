# Changelog

## 1.3.4.160-beta

### New Content

- Support for the Minecraft 26.2 and newer loot table schema. On such a
  generator the element writes pool and entry conditions as a single `condition`
  object, uses `type` for condition and function types, and uses `modifier` for
  entry functions.
- Block-state conditions are written as `minecraft:match_block` with `blocks`
  and `state`, and a main-hand shears or Silk Touch check becomes the built-in
  `minecraft:tool/can_shear` or `minecraft:tool/can_silk_touch` condition.
- Definitions for Forge 1.12.2, 1.20.4, 1.20.6, 1.21.1, 1.21.8 and 26.3,
  NeoForge 1.21.10, 1.21.11, 26.2 and 26.3, Fabric 1.20.4, 1.21.11, 26.1.2,
  26.2 and 26.3, and Data Pack 1.21.10, 26.2.x and 26.3.x.

### Changes

- The plugin targets MCreator 2026.3, requires Java 25 and declares the 2026.3
  generator versions.
- Tables built for a 1.21.5 to 1.21.11 or 26.1.x generator keep the earlier
  condition and function schema, so the existing generator range is unchanged.
- Several conditions on the same pool or entry combine into one
  `minecraft:any_of` term list on 26.2 and newer, matching the single condition
  slot of the new schema.
- The bundled compile-only MCreator API and Gson jars are updated for 2026.3,
  and the build uses the same Gradle version as the MCreator plugin workspace.

## 1.2.0.111-beta

### Changes

- The source-dependency labels use consistent wording in Chinese and English:
  source entity, immediate source entity, source player and provided damage
  source.
- The pool branch labels (`if condition`, `entries`, `else if condition`,
  `else entries`) and the potion item-type dropdown follow the active MCreator
  language.
- The mod element icons in the bundled themes use the current artwork.

## 1.2.0.109-beta

### New Content

- Data Pack generator definitions for 1.16.5, 1.17.1, 1.18.2, 1.19.2, 1.19.4,
  1.20.1, 1.20.4, 1.20.6, 1.21.1, 1.21.4 and 1.21.8. Each definition matches
  the corresponding Java generator definition and writes into the Data Pack
  data tree.

### Changes

- The minor version is now `1.2.0`; the build number keeps increasing on every
  saved change.
- The 1.16-1.19.4 and 1.20-1.20.6 format references cover Data Pack paths,
  generator mappings and the version-gated skip and warning behavior.

## 1.1.1.106-beta

### New Content

- Chest loot-table type with a searchable, localized selector for 57 vanilla
  chest and structure paths. Chest tables write under `loot_table/chests/` on
  1.21 and later, and they reject conditions that need the absent tool,
  block-state or explosion-radius context.
- Entity sprinting and sneaking flag conditions.
- A `LootTableConditionSafe` output for block, world, weather, time and random
  conditions. Nested loot-table entries accept only this output, so entity-,
  item- and damage-dependent conditions cannot make the nested table context
  invalid at runtime.

### Changes

- Enchantment condition labels consistently end with "on item".
- The enchantment range defaults to Integer 1 through Infinity, and an Infinity
  upper bound omits `max`.
- The full custom-name item producer uses inline inputs.

## 1.1.1.96-beta

### Fixes

Fixed 1 bug(s).

- A loot table with a potion or tipped-arrow item could fail to load because
  the `minecraft:item_name` component was written as an inline object instead
  of an escaped JSON string.

### Changes

- The supported Fabric range ends at 1.21.8.

## 1.1.1.92-beta

### Fixes

Fixed 2 bug(s).

- A potion or tipped-arrow item showed its selected effect twice, because a
  base potion template was written next to the custom effect list.
- A potion or tipped-arrow item showed the name "Uncraftable Potion" instead of
  the generated effect name.

### New Content

- Exact item-enchantment-level condition and exact item-durability condition,
  available next to the existing range variants.

## 1.1.1.88-beta

### New Content

- Complex entity potion-effect range condition with duration and amplifier
  sockets.
- The `Infinity` number provider, usable as an upper bound of the durability,
  enchantment-level and item-count ranges.
- Merged range conditions for durability, enchantment level and item count; a
  lower bound of 0 omits `min` and an Infinity upper bound omits `max`.
- Simple and advanced `minecraft:set_name` item producers; the advanced form
  accepts a complete JSON text component.
- A warning when a conditional nested loot table is referenced from a Block
  table, because its conditions are evaluated against the breaking player.

### Changes

- Complex pools no longer insert a sample condition or item, and their first
  branch is labelled `if condition`. Simple pools start with one simple item
  entry.

## 1.1.0.80-beta

### New Content

- Version-aware generation for the older Forge generators:
  - 1.16 uses static `set_nbt` enchantments and zero for score providers.
  - `set_contents` is skipped on 1.16-1.17 and uses `type` on 1.18-1.20.4.
  - Nested loot tables use `name` before 1.21 and `value` from 1.21.
  - Location predicates use `structure` on 1.19-1.20.4, `feature` earlier and
    `biomes`/`structures` from 1.20.5.
  - Damage predicates use `tags` from 1.19.4 and the boolean fields earlier.
  - Enchantment functions use `enchantments`/`treasure` before 1.21 and
    `options` from 1.21.
  - Count increase uses `looting_enchant` before 1.21 and
    `enchanted_count_increase` from 1.21.

### Changes

- Potion item inputs are inline by default.

## 1.1.0.77-beta

### New Content

- Potion effect item component that creates a potion, splash potion, lingering
  potion or tipped arrow with a selected effect, amplifier and duration.
- The generated potion data is version-specific: numeric `CustomPotionEffects`
  NBT on 1.20-1.20.1, namespaced `custom_potion_effects` NBT on 1.20.2-1.20.4
  and the `minecraft:potion_contents` component on 1.20.5 and later.

## 1.1.0.75-beta

### Fixes

Fixed 1 bug(s).

- All three condition-aware pool blocks could fail to load in the editor with
  `Expected BEGIN_OBJECT but was STRING at path $.statements[0]`.

### New Content

- The nested loot-table entry has a condition socket; conditions are emitted
  next to its table reference, weight and functions.

## 1.1.0.74-beta

### New Content

- Block condition "A and B are the same block", defaulting to the provided
  blockstate and an empty block selector.

### Changes

- Condition-aware pools use a native `if` / `else if` / `else` mutator: the
  mutator exposes only the optional `else if` and `else` rows, the base `if`
  branch stays in the block body, and `else` stays last.
- `All conditions` and `Any condition` start with two empty condition rows.
- The circular loot-table reference warning follows the active MCreator
  language.

## 1.1.0.1-beta

### Fixes

Fixed 1 bug(s).

- A condition-aware pool block could not be dragged because its drag preview
  failed with `The insertion marker manager tried to create a marker but the
  result is missing an input`.

## 1.0.3.73-beta

### Fixes

Fixed 1 bug(s).

- The block and entity NBT condition labels failed to render their toolbox
  categories because the label placeholders did not match the three block
  arguments.

### Changes

- `All conditions`, `Any condition` and `Not` start with an empty input instead
  of an embedded example condition.
- The Block conditions and Entity conditions subcategories stay visible with
  their own toolbox assignments.
- Every A-type condition block uses the condition green, and the three
  scoreboard providers use the Numbers blue.

## 1.0.3.67-beta

### New Content

- Three scoreboard number providers under Numbers: entity context score, fixed
  player-name score and fixed UUID score, each writing `minecraft:score` with a
  literal scale.
- A warning whenever a nested loot-table entry or a loot-table-contents block
  references another table, because a direct or indirect self-reference can
  crash the game or prevent world loading.

### Changes

- Every condition is an A-type `LootTableCondition` value block; a pool or
  entry condition socket accepts one condition value instead of a statement
  chain.
- `All conditions`, `Any condition` and `Not` are dynamic A-1 condition
  combiners at the root of the Conditions category.
- The three alternatives pools use dynamic `if` / `else if` condition and entry
  rows, with a single bottom `else` row.

## 1.0.3.61-beta

### New Content

- Three deep-green alternatives pool blocks: `if`, `if` + `else if`, and `if` +
  `else`. They generate a `minecraft:alternatives` entry with an optional final
  unconditional branch.
- Two entries that call another loot table, with optional functions. The entry
  uses `value` on 1.21 and later and `name` on older generators.
- An item component that fills a container from another loot table with
  `minecraft:set_contents`.
- A weight field on the compact item entry.

### Changes

- The boolean selector label no longer repeats "True/false" before the
  selector.
- Context dependencies use bold text in the category colours.
- The equals sign in NBT comparisons is fixed and no longer editable.
- Multi-row blocks right-align the item and count or value inputs of every row.
- The container item component defaults to a shulker box.

## 1.0.3.55-beta

### New Content

- Conditions parent category with block, entity, item, damage and world
  subcategories.
- Condition-free Pool with rolls block.
- A bold, colour-coded context dependency summary in the editor header.

### Changes

- Block-state boolean, integer and enum conditions take a text input for the
  property name and a typed input for the compared value; the equality
  operator is fixed.
- World conditions use the native earth-yellow colour, the Minecraft components
  category the native red, and loot table and pool blocks the deep green.
- Exact damage-type conditions are skipped with a warning because Minecraft
  1.21.1 has no exact damage-type predicate.
- Killed by player or pets checks the tamed-mob NBT marker `Tame:1b` instead of
  matching individual pet entity types.

## 1.0.3.52-beta

### New Content

- Item predicate conditions for item identity, durability bounds, item count
  bounds and custom logic, number and text NBT values.
- Damage conditions with damage-type and damage-tag blocks, plus a reusable
  source-damage value block.
- Killed by player or pets as an `any_of` approximation of the missing vanilla
  aggregate condition.
- An Item components category for the A-type item producers.
- NBT tag names as text value inputs, with logic, number and text value inputs
  for block and entity NBT.

### Changes

- Container rows default to an empty item selector and Integer 1, use an
  expanded layout and right-align both inputs.
- The empty item selector and the empty text block drop their leading nouns.
- Same-level item predicates merge into one `match_tool` or
  `entity_properties.equipment.mainhand` predicate when their keys do not
  conflict.

## 1.0.3.45-beta

### Fixes

Fixed 4 bug(s).

- A 1.20.5+ item component could be serialized incorrectly for string NBT and
  container contents.
- A container row with a floating-point count produced an invalid
  `set_contents` entry.
- The boolean and empty-text blocks were rejected by Blockly field validation,
  which also broke the default-value blocks used by the NBT and container
  producers.
- An empty Loot conditions category stayed in the toolbox.

### New Content

- Boolean, number and text custom-NBT item value blocks, writing
  `minecraft:set_custom_data` on 1.20.5 and later and `minecraft:set_nbt` on
  older generators.
- An expandable item-with-contents block; each row has an item socket and a
  count provider and the block writes `minecraft:set_contents`.
- A true/false selector in Logic and an empty text block in Minecraft
  components.

### Changes

- The A-1 item producers moved to the Loot tables category.
- Random chance moved to Logic and uses the native logic colour.
- The main-hand item block moved to Entity conditions.

## 1.0.3.41-beta

### Changes

- The Functions category and all six function blocks use the purple colour 280.
- The compact item entry label is `Item %1, count %2`.

## 1.0.3.38-beta

### New Content

- Functions toolbox category, with Add value moved into it.
- Five function blocks: uniform enchantment bonus, binomial enchantment bonus,
  ore-drop enchantment bonus, enchanted count increase and limit count.
- A simple item entry with item and count sockets only.
- Minimum and maximum level sockets on the random enchantment item with the
  treasure checkbox.

### Changes

- Block is tagged appears in the Block conditions category, and the
  structure-tag block is labelled Current structure is tagged.
- The random-any enchantment item writes `minecraft:enchant_with_levels` with a
  uniform level range, because 1.21.1 `enchant_randomly` has no level bounds.

## 1.0.3.32-beta

### New Content

- Enchantment level rows of item with enchantments take a
  Number/NumberProvider socket, so levels accept integers, floats, Uniform,
  Binomial and nested providers.
- Four randomized enchantment item blocks: one of those enchantments at a
  random level, any enchantment at a random level including treasure, levels
  with the listed enchantments, and levels including treasure.
- World conditions: absolute time, time of day, periodic time, dimension,
  biome, biome tag, structure, structure tag, smokey, light level and range,
  x/y/z position and ranges, and block tag.
- Same-level `minecraft:location_check` conditions merge into one predicate
  when their keys do not conflict.

### Changes

- The treasure checkbox maps to the 1.21.1 `options` field: checked omits
  `options`, unchecked limits to `#minecraft:on_random_loot`.
- A non-constant time-check period produces a warning and skips that condition,
  because 1.21.1 requires a constant period.

## 1.0.3.24-beta

### New Content

- Item with enchantment A-1 value block. It outputs `MCItem`, starts with one
  enchantment row, supports add and remove rows and writes
  `minecraft:set_enchantments`.
- Nested and, or and not controls, an empty Item selector value block and an
  Item selector entry input.

### Changes

- The preset-template selector and the multi-enchantment condition block are
  gone. Tables that used the old condition need the Item with enchantment value
  block instead.
- The legacy `loottable_number`, `loottable_inverted`,
  `loottable_block_state_property`, old single-level enchantment and old
  uniform-function blocks are removed; affected workspaces need those parts
  rebuilt.
- The editor header uses separate target controls: a block icon selector for
  Block tables and a native entity-selector button for Entity tables.
- Provided blockstate follows the effective manual block path, so
  `mymod:blocks/custom_ore` provides `mymod:custom_ore`.
- Entity automatic paths normalize mapped names such as
  `minecraft:entities/EntityType.ZOMBIE` to `minecraft:entities/zombie`.

## 1.0.3.21-beta

### New Content

- Logic category with nested and, or and not conditions. and and or write
  `all_of` and `any_of`; not with several children writes
  `inverted(all_of(...))`.
- An empty Item selector block in Minecraft components; item entries use an
  item input with the selector as default.
- A multi-enchantment item condition with add and remove rows and a per-row
  enchantment selector plus minimum level.

### Changes

- The legacy `loottable_inverted`, `loottable_number`,
  `loottable_function_set_count_uniform`, `loottable_item_has_enchantment` and
  `loottable_block_state_property` blocks are removed; affected workspaces need
  those parts rebuilt with the current logic, number, enchantment or
  block-state blocks.
- The editor header replaces the target text field and Select button with an
  icon selector, and manual and automatic mode disable the opposite control.
- Entity automatic paths normalize mapped names such as
  `minecraft:entities/EntityType.ZOMBIE` to `minecraft:entities/zombie`.

## 1.0.3.16-beta

### Fixes

Fixed 2 bug(s).

- Block loot tables rejected or skipped Source entity, Immediate source entity
  and Source player, although the block breaker is available as `this`.
- The breaker's main-hand tool could not be used for an enchantment check in a
  Block table.

### New Content

- Minimum-only and range enchantment condition blocks. Both take an item input,
  an enchantment selector and integer level inputs, and the range block writes
  `levels` with `min` and `max`.

## 1.0.3.14-beta

### Fixes

Fixed 1 bug(s).

- Float and Float provider blocks showed `1` instead of `1.0`, and older
  whole-number values were not normalized to a visible decimal point.

## 1.0.3.11-beta

### Fixes

Fixed 2 bug(s).

- The entity potion-effect condition was rejected in Block tables, so a table
  could not test the player who breaks the block.
- Item enchantment predicates used a non-vanilla shape instead of the 1.21
  `enchantments` list with a `levels` range object.

### Changes

- A target-entity input on a Block table reports a warning because the entity
  is only available for player drops; source-entity and source-player inputs are
  skipped in that context.
- Enchantment ids are normalized to lower case.

## 1.0.3.7-beta

### Fixes

Fixed 2 bug(s).

- Terminal Integer and Float blocks were wrapped as constant providers, so
  uniform bounds were invalid. They now write a bare JSON number, and only the
  two provider constant blocks write
  `{"type":"minecraft:constant","value":...}`.
- The obsolete Set count uniform function stayed in the toolbox.

### New Content

- Uniform number provider with two nested number or provider sockets, and
  Binomial number provider with integer trials and float probability sockets.
- Add value function block writing a `minecraft:set_count` function with
  `"add": true`.
- Float blocks default to `1.0` and keep a decimal point in generated JSON even
  when the value is whole.

## 1.0.3.5-beta

### Fixes

Fixed 2 bug(s).

- Pools, entries, conditions and functions could not be connected, because
  `previousStatement` and `nextStatement` used the object check form instead of
  Blockly's string form.
- The block selector showed a `Block to test` prefix.

### New Content

- Number block split into Integer, Float, Integer provider and Float provider.
  Integer blocks truncate decimal input and add a validation warning; float
  blocks keep the decimal part.
- Entry counts and the set_count uniform and set_count add inputs accept number
  values and number providers, serialized recursively.
- The default item count uses the Integer block with value 1.

## 1.0.3.2-beta

### New Content

- Block and entity NBT logic, number and text comparisons. Block NBT uses
  `minecraft:location_check`; entity NBT uses `minecraft:entity_properties`.
- Immediate-source-entity and source-player dependency blocks. Source entity
  resolves to the indirect damage source (`attacker`), immediate source entity
  to `direct_attacker` and source player to `attacking_player`.
- Entity main-hand item block and the item enchantment condition. A check on a
  main-hand item writes an entity equipment predicate; a check without an item
  input falls back to `minecraft:match_tool`.
- An item count value input plus the independent set_count uniform and
  set_count add loot-function blocks.
- A Minecraft components toolbox category, an item condition category and a
  number category.
- Entity blocks use the native entity colour, item blocks the native item
  colour and NBT blocks the native logic, math and text hues.
- Strict Blockly connection checks for pools, entries, conditions and
  functions, so incompatible statement blocks can no longer be stacked.

## 1.0.2.1-beta

### New Content

- The loot table start block is hidden from the toolbox and cannot be deleted;
  each loot table has exactly one entry point.
- Block-state boolean, integer and enum comparison conditions.
- An entity potion-effect condition using `minecraft:entity_properties`.
- Provided-blockstate, block-selector, event/target-entity and source-entity
  value blocks. The provided blockstate resolves to the block selected by the
  loot table element, and the entity dependencies resolve to `this`,
  `attacker` or `attacking_player` for the loot context.

## 1.0.1.8-beta

### Fixes

Fixed 2 bug(s).

- The Blockly toolbar threw a null string paint exception on every repaint and
  made the new-element editor appear unresponsive, because the
  `blockly.search_loottable` localization key was missing.
- The initial workspace load could block the UI until the WebView execution
  timeout, because validation ran on the Swing event dispatch thread.

## 1.0.1.7-beta

### New Content

- Blockly Loot Table mod element with Block and Entity contexts.
- Blockly editor type, block definitions and four toolbox categories for pools,
  entries and condition blocks.
- Condition scope registry covering `random_chance`, `killed_by_player`,
  `survives_explosion`, `weather_check`, `inverted` and
  `block_state_property`.
- Blockly warning markers, compile notes and save-time validation for illegal
  condition scopes.
- Version-aware JSON generation: `loot_tables` before 1.21, `loot_table` from
  1.21 and `random_sequence` from 1.20.
- Two built-in Blockly templates: block ore drop with a chance and entity rare
  drop with a player kill.
- Generator definitions for the Forge, NeoForge and Fabric 2026.1 generator
  names.

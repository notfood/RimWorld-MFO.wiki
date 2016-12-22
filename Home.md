## Welcome to the RimWorld MFO
Mod Friendly Overrides is a Def injector that uses simple yet powerful xml syntax to alter vanilla Core Rimworld XML files before they are processed.

It introduces the **Override.Def** which is the base of the whole mod.
### Basic Usage
```xml
<Override.Def Target="Gold">
  <description>Basic Usage</description>
</Override.Def>
```
In this example MFO is directed to find the target defName **"Gold"**. After MFO locates the target it proceeds to replace the contents of every field it finds inside, in this case the field ThingDef.description is set to **"Basic Usage"**. When you load Rimworld, you will find that the description of Gold has been changed.

## Filters
Override.Def has the Filter attribute, their job is to select a defName for MFO to inject the fields, these simplify many tasks and can even target multiple defName. Several useful filters are offered by default, they are pretty flexible and if none suits your needs, MFO offers an interface for custom Filters.

### Name Filter
By default, if Filter attribute is ommited, it sets to the Name Filter. It overrides a single named def target.
- Type
 - Optional. Defaults to ThingDef. A classType to be searched in the DefDatabase, ThingDef, RaceDef, RecipeDef, etc. Even modded Defs are supported.
- Target
 - Required. The defName of your target, pretty much the identifier. It can be given a comma separated list of defNames.
```xml
  <Override.Def Filter="Name" Type="ThingDef" Target="Jade,Silver">
    <description>Name Filter test</description>
  </Override.Def>
```
```xml
  <!-- Shiny metals -->
  <Override.Def Target="Gold,Silver">
    <description>Component Insert test</description>
    <comps>
      <li Class="CompProperties_Glower">
        <glowRadius>15</glowRadius>
        <glowColor>(217,112,33,0)</glowColor>
      </li>
    </comps>
  </Override.Def>
```
```xml
  <!-- ResearchPrerequisites -->
  <Override.Def Target="TableSculpting">
    <description>Research Prerequisites test</description>
    <researchPrerequisites>
      <li>MicroelectronicsBasics</li>
    </researchPrerequisites>
  </Override.Def>
```
```xml
  <!-- Miniaturisation -->
  <Override.Def Target="TableButcher">
    <description>Miniaturisation test</description>
    <minifiedDef>MinifiedFurniture</minifiedDef>
  </Override.Def>
```

### Category Filter
Searches ThingDef.category for matches. Multiple Return.
- Category
 - It's the enum from Verse.ThingCategory
 - It can be: None, Pawn, Item, Plant, Building, Filth, Projectile, Mote, Ethereal, Attachment, Skyfaller
```xml
<Override.Def Filter="Category" Category="Skyfaller">
  <description>Category Filter test</description>
</Override.Def>
```

### Race Filter
Searches ThingDef.race. Multiple return.
- Race
 - Available races are: Human, Humanlike, Animal, Mechanoid
```xml
  <Override.Def Filter="Race" Race="Humanlike">
    <description>Race Filter test</description>
  </Override.Def>
```
```xml
  <Override.Def Filter="Race" Race="Humanlike">
    <inspectorTabs>
      <li>Hospitality.ITab_Pawn_Guest</li>
    </inspectorTabs>
    <inspectorTabsResolved Mode="Append" Parser="ITab">
      <li>Hospitality.ITab_Pawn_Guest</li>
    </inspectorTabsResolved>
  </Override.Def>
```

### Trade Filter
Helpful to add items to multiple traders in one go.
Searches through TraderKinDefs. Pretty much a regex for their defName. Multiple return.
- Category
 - Required. Available Categories: Caravan, FactionBase, Orbital, Visitor
- Tech
 - Optional. Available Tech: Neolithic, Outlander
- Role
 - Required. Available Roles: BulkGoods, CombatSupplier, Exotic, PirateMerchant, Slaver, Standard
```xml
<Override.Def Filter="Trader" Category="Caravan" Tech="Outlander" Role="BulkGoods">
  <stockGenerators>
    <li Class="StockGenerator_SingleDef">
      <thingDef>Jade</thingDef>
      <countRange>
        <min>400</min>
        <max>600</max>
      </countRange>
    </li>
  </stockGenerators>
</Override.Def>
```

### Match Filter
A very flexible filter, can filter for any field in the Type. It understand all the basic types, string, numeric, enums. It tries to suit the value to the selected field, very friendly and forgiving.
- Type
 - Required. The class Type to target. Can be any Def.
- Match
 - Required. An expression to filter for. Separate multiple fields with *or* or *and*. The syntax is field=Value.
```xml
  <Override.Def Filter="Match" Type="ThingDef" Match="mineable=True">
    <description>Match Filter test</description>
  </Override.Def>
```

### LinQ Filter
An even more powerful version of the Match filter, when you want to do complex operations, it can do math, call functions and more. It's seemingly similar to SQL language. The tradeof is in complexity. It's more rigid when it comes to field values to compare, obeys all LinQ rules.
- Type
 - Required. The class Type to target. Can be any Def.
- Match
 - Required. A valid LinQ Expression.
```xml
  <Override.Def Filter="Linq" Type="ThingDef" Match="mineable=True">
    <description>Linq Filter test</description>
  </Override.Def>
```

## Comparers

## Parsers

## Debugging
You will want to enable debugging when you are writing filters. To enable verbose you add the attribute Debug="True" to the Override.Def. It'll output helpful information in Rimworld console.
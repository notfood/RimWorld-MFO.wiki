## Welcome to the RimWorld MFO
Mod Friendly Overrides is a Def injector that uses simple yet powerful xml syntax to alter vanilla Core Rimworld XML files before they are processed.

It introduces the **Override.Def** which is the base of the whole mod.
### Basic Usage
```xml
<Override.Def Type="ThingDef" Target="Gold">
  <description>Name Filter test</description>
</Override.Def>
```
In this example MFO is directed to find the target defName **"Gold"** under the classType **"ThingDef"**. After MFO locates the target it proceeds to replace the contents of every field it finds, in this case the field ThingDef.description is set to **"Name Filter test"**. When you load Rimworld, you will find that the description of Gold has been changed.

## Filters
Override.Def has the Filter attribute, their job is to select a defName for MFO to inject the fields, these simplify many tasks and can even target multiple defName. Several useful filters are offered by default, they are pretty flexible and if none suits your needs, MFO offers an interface for custom Filters.

### Name Filter
By default, if Filter attribute is ommited, it sets to the Name Filter. It overrides a single named def target.
- Type
 - A classType to be searched in the DefDatabase, ThingDef, RaceDef, RecipeDef, etc. Even modded Defs are supported.
- Target
 - The defName of your target, pretty much the identifier.
```xml
<Override.Def Filter="Name" Type="ThingDef" Target="Gold">
  <description>Name Filter test</description>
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
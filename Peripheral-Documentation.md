Thaumic Tinkerer makes some of it's blocks, along with some base Thaumcraft blocks be usable as ComputerCraft peripherals. 

### Documentation Index
**Thaumic Tinkerer:**
* [Dynamism Tablet](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#dynamism-tablet-commands)
* [Kinetic Attractor](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#kinetic-attractor-commands)
* [Corporeal Attractor](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#corporeal-attractor-commands)
* [Aspectalyzer](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#aspectalyzer-commands)
* [Transvector Interface](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#transvector-interface-commands)

**Thaumcraft**
* [Everything that has Aspects you can see with Goggles of Revealing](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#aspect-container-commands)
* [Deconstruction Table](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#deconstruction-table-commands)
* [Brain in a Jar](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#brain-in-a-jar-commands)
* [Arcane Ear](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#arcane-ear-commands)
* [Arcane Bore](https://github.com/Vazkii/ThaumicTinkerer/wiki/Peripheral-Documentation#arcane-bore-commands)

## Dynamism Tablet Commands
**getRedstone()**  
_Returns: boolean_  
Gets if the tablet is in Redstone Control mode.  
  
**setRedstone(boolean)**  
_Returns: nil_  
Sets the tablet's Redstone Control mode to the one specified.  

**getLeftClick()**  
_Returns: boolean_  
Gets if the tablet is in Left Click mode.  

**setLeftClick(boolean)**  
_Returns: nil_  
Sets the tablet's click mode to the one specified, false is Left Click, true is Right Click.  

**getRotation()**  
_Returns: int_  
Gets the rotation of the tablet.  

**setRotation(int)**  
_Returns: nil_  
Sets the tablet's rotation the the one passed in. Valid values are between 0 and 3, inclusive.  

**hasItem()**  
_Returns: boolean_  
Gets if the tablet has an item in it.  

**trigger()**  
_Returns: boolean_  
Triggers the tablet to do it's action. Even if it normally wouldn't. Returns false if the tablet is already working, true if it triggered.

## Kinetic Attractor Commands
**isPulling()**  
_Returns: boolean_  
Gets if the attractor is pulling in (blue mode).  

**setPulling(boolean)**  
_Returns: nil_  
Sets the attractor's mode to the one passed in, true is blue, false is red.  

**getSignal()**  
_Returns: int_  
Gets the redstone signal currently being applied to the attractor.  

## Corporeal Attractor Commands
**Commands Inherited from Kinetic Attractor, see above**

**getAdultSearch()**  
_Returns: boolean_
Gets if the attractor is looking for adult animals.  

**setAdultSearch(boolean)**  
_Returns: nil_  
Sets the attractor's search mode for animals, true for adults, false for children.  

## Aspectalyzer Commands
**hasItem()**  
_Returns: boolean_  
Checks if there's a item in the inventory.  

**itemHasAspects()**  
_Returns: boolean_  
Checks if the item in the inventory has aspects.  

**getAspects()**  
_Returns: string array_  
Gets an array representing  the list of all aspects in the item in the inventory.  

**getAspectCount(string)**
_Returns: int_  
Gets the amount of aspects in the item of the type passed in.  

## Transvector Interface Commands
**Commands Inherited from Aspect Container, see below**  

**isBound()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to something.  

**isInventory()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to an inventory.  

**isSidedInventory()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a sided inventory.  

**isFluidContainer()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a fluid container.  

**isMJHandler()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a block that accepts MJ power (from BuildCraft).  

**isEUHandler()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a block that accepts EU power (from IC2).  

**isRFHandler()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a block that accepts RF power (from Thermal Expansion).  

**isAspectContainer()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to a block that contains aspects (see Aspect Container Commands below, if this is true, these commands can be used).

**isAspectTransport()**  
_Returns: boolean_  
Gets if the Transvector Interface is bound to an aspect transport block (a block that can be hooked to essentia tubes).  

## Aspect Container Commands
**Or everything that has Aspects you can see with Goggles of Revealing**  
**getAspects()**  
_Returns: string array_  
Gets an array representing the list of all aspects in the block.

**getAspectCount(string)**  
_Returns: int_  
Gets the amount of aspects in the block of the type passed in.  

## Deconstruction Table Commands
**hasAspect()**  
_Returns: boolean_  
Gets if the table has an aspect in it.  

**hasItem()**  
_Returns: boolean_  
Gets if the table has an item in it.  

**getAspect()**
_Returns: string_  
Gets the aspect in the table, returns nil if there's none.

## Brain in a Jar Commands
**getXP()**  
_Returns: int_  
Gets the amount of XP in the jar.

## Arcane Ear Commands
**getNote()**  
_Returns: int_  
Gets the note the ear is set to.  

**setNote(int)**  
_Returns: nil_  
Sets the ear's note to the one passed.  

## Arcane Bore Commands
**hasPickaxe()**  
_Returns: boolean_  
Gets if the bore has a pickaxe.  

**hasFocus()**  
_Returns: boolean_  
Gets if the bore has a focus.  

**isPickaxeBroken()**  
_Returns: boolean_  
Gets if the pickaxe in the bore (if any) only has 1 durability point left.  

**isWorking()**  
_Returns: boolean_  
Gets if the bore is working.  

**getRadius()**  
_Returns: int_  
Gets the radius of the bore's mining power.  

**getRadius()**  
_Returns: int_  
Gets the speed of the bore's mining power.  

**hasNativeClusters()**  
_Returns: boolean_  
Gets if the bore can get native clusters.  

**hasSilkTouch()**  
_Returns: boolean_  
Gets if the bore has silk touch.

**getFortune()**  
_Returns: int_  
Returns the level of fortune the bore has.
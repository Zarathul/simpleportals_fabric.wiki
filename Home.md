![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/simpleportalsbanner.png?token=ABPRMTEBSNEZHZRVKJTUTG3AABCMM)

Simple Portals is a mod that adds constructable portals that allow intra- and interdimensional travel between them as long as they have the same address.

# Features
* Allows travel between dimensions.
* Can be build in different sizes 3x3 up to 7x7 (default).
* Horizontal and vertical portals.
* Old school address system using the corner blocks.
* Item based power system.

# Recipes

Default recipes can be changed using data packs.

Portal Frame (obsidian, lapis lazuli, ender pearl)

![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/portalframerecipe.png?token=ABPRMTC64M3W3VVEMLDXROLAABCWY)

Power Gauge (portal frame, redstone)

![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/portalgaugerecipe.png?token=ABPRMTBQ4CMRQZVK5M7NIDTAABC2E)

Portal Activator (emerald, eye of ender, gold ingot)

![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/portalactivatorrecipe.png?token=ABPRMTCMHIXG4NBYQWRWGO3AABC4C)

# Mechanics

## Portal construction

The portal is constructed similar to the nether portal. It needs to be rectangular and can be of any size between 3x3 and 7x7 (intermediate sizes like 3x6 also work). The 4 corners of the portal must be filled with any combination of simple blocks (non-tileentity). These 4 blocks represent the portals address. To activate the portal right click with the portal activator on any of the inner faces of the portal frame (just like you would with flint and steel and the nether portal). The portal activator can also be used by a dispenser. The dispenser must face the block in front of any of the inner faces of the portal frame.

![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/standingportal.png?token=ABPRMTC6XVL4ZT7GHLGZOL3AABDES)
![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/lyingportal.png?token=ABPRMTH5U7SKFHSTJBZVIX3AABDEW)
![](https://raw.githubusercontent.com/Zarathul/mcmodwikis/master/simpleportals/dispenseractivation.png?token=ABPRMTATZAKRT3QJNS6L5ATAABDE4)

## Addresses

As stated before, the 4 corner blocks represent the portals address. The order of the corner blocks does not matter. The address only consists of the types of the corner blocks and their count. For example diamond blocks on the left and gold blocks on the right is the same as gold blocks on the left and diamond blocks on the right or any other order of 2 diamond and 2 gold blocks. Meta data of blocks is also considered, so using differently colored wool will yield different addresses. If more than 2 portals share the same address a random destination portal is chosen. If there is not enough room around a portal for the player to fit in, that portal is not considered a valid destination.

![](https://github.com/Zarathul/mcmodwikis/blob/master/simpleportals/simpleportalsaddresses1.png)
![](https://github.com/Zarathul/mcmodwikis/blob/master/simpleportals/simpleportalsaddresses2.png)

## Power system

By default using a portal costs 1 power and portals can store up to 64 power. Both values can be changed in the config. Power is added to the portal by throwing in a power item (ender pearls by default). To visualize a portals current power level or for automation purposes replace a portal frame with a power gauge and place a comparator next to it. This works the same as with a chest. The redstone signal strength is based on the power stored.
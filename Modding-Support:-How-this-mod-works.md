Since some people are looking into mods that work similarly to TF, I'll give a basic rundown of the basic setup.

# Setting up tools
All tools in TF are individual items defined in [items/tools](https://github.com/Jaco909/Tool-Forge/tree/main/main/java/gunsmith/items/tools). For this explanation, I'll be referring to [ModularPickaxe](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularPickaxe.java).

## Stats are stored in the parts
TF tools do not store any stats inside the tool, but rather pull all stats from the parts that they are created with. Every part saves its stats into its `getDefaultItem()` as GND data, which makes it so that every part comes with the relevant GND data by default. For example, here is the `getDefaultItem()` of the [Demonic Pickaxe Head](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/parts/barrels/pickaxe/HeadPickaxeDemonic.java#L19C26-L19C40).
```java
public InventoryItem getDefaultItem(PlayerMob player, int amount) {
	InventoryItem self = super.getDefaultItem(player,amount);
	self.setGndData(self.getGndData()
			.setString("BarrelItem",this.getStringID())
			.setFloat("toolTier",2)
			.setInt("attackDamage",20)
			.setFloat("HeadDPSUpgrade1",245F)
			.setFloat("HeadDPSUpgrade10",588F)
			.setFloat("HeadDamageUpgrade1",84F)
			.setFloat("HeadDamageUpgrade10",156F)
			.setInt("toolDpsFlat",125)
			.setFloat("Rarity",1F)
			.setString("BarrelName","Demonic"));
	return self;
}
```
This defines the following data into the part:
* "BarrelItem" - The string name of the part
* "Tooltier" - The tool's object destruction tier
* "attackDamage" - The tool's mob attack damage
* "HeadDPSUpgrade#" - Used to calculate upgrade DPS
* "HeadDamageUpgrade#" - Used to calculate upgrade attack damage
* "toolDpsFlat" - The tool's object damage
* "Rarity" - Used to calculate the color of the tool's name
* "BarrelName" - The text name of the part

A list of valid attributes can be found in [PartMatItem](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/parts/PartMatItem.java).

This data is fed back into the tool when it pulls up the [defined part](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularPickaxe.java#L69) in `defaultBarrel()`. This is done so that tools have a fallback part for when a part item is missing.

## How part stats are applied
All tools use [ModularBase](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularBase.java) for applying stats. This stores all the methods needed to override the base tool methods that define stats. This is done so that tools aren't all running calculations in their own tool and use one unified code. For example, ModularPickaxe overrides the default `getToolTier()` with [its own method](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularPickaxe.java#L400), which calls the [method stored in ModularBase](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularBase.java#L451). These methods take the default GND data of all three stored parts (and bonuses) and combine the output into the desired stat.

## Setting up the name
Tools also use ModularBase when setting up the name. Every tool overrides it's base `getDisplayNameTooltips()` with the method [found in ModularBase](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularBase.java#L33). This method handles a few things:
1. If a tool has no valid parts attached (missing GND data), it defaults to using the item's `stringID`. This is used if it is displayed somewhere such as the crafting menu, cheat menu, or item collection menu.
2. The tool's name is defined by pulling the body part's `stringID` and appending "Name" to it, then pulling the translation defined in the lang file. It then does the same with the barrel part, or the stock part if it is a ModularGun-based tool. It then pulls the item's translated name, resulting in a three-word name listed as "[Body] [Barrel/Stock] [Item]".
3. It applies a rarity color based on the combined value of the `Rarity` keys in each part.
4. If the tool has a `"name"` key in it's GND data, it will instead use that name.
5. It will display the tool's current upgrade tier (vanilla method behavior)

## Setting up the icon & attack texture
Each tool handles it's [visuals independently](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/items/tools/ModularPickaxe.java#L306). For the item icon, each part's item is called using the stored part's `stringID` and the item's texture is pulled. It then displays all three texture at once, meaning tool icons are actually three textures rendering over each other. The order that these texture render in can be defined, with body textures being rendered over other parts by default.

Attack textures are handled slightly differently. Each part's texture is called the same way as the icon, but instead checks inside `player/weapons` for the part's texture. It will also load a "base" blank texture found in each tool's directory. The method will take the base texture and merge each part's texture onto it. For melee weapons, the texture will then be resized based on the attack range stats & bonuses of the item. This texture is finalized and then saved into `%APPDATA%/Necesse/cfg/mods/ToolForge/attackTextures`. This saves the client from having to repeat this process every attack frame.

If an attack texture is loacted in said directory with a matching name, it is automatically pulled. If it is not found, the tool will use a vanilla attack texture until the texture generation process completes.

This process must be done inside `drawIcon()`, as attempting to generate the texture during the attack state will cause OpenGL to crash.

### Attack Textures and Multiplayer
Since the attack textures are generated inside `drawIcon()`, this means other clients in multiplayer will not generate the texture unless they also generate the icon. Therefore, when a client detects that it is missing a texture, it sends out a [RequestItemPacket](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/packets/RequestItemPacket.java) to the server. This packet pulls the requested item and prints out the item's icon into the chat window. This forces all clients to then generate the attack texture if they're missing it.

This feature is a bit buggy, and will be changed to a dedicated form in later updates.

# Combining parts into tools
Parts are combined into tools in [GunsmithContainerForm](https://github.com/Jaco909/Tool-Forge/blob/main/main/java/gunsmith/forms/gunsmith/GunsmithContainerForm.java). The object is a heavily modified version of the repair station from the Durability mod, which itself is a modified version of the vanilla upgrade station. Each slot checks to see if the part has the corresponding `"Part"` GND key (Barrel, Body, Stock). If all part keys are correct, it then checks to see if the `"Type"` GND key in each part matches. If both pass, then it displays the generated tool and allows the player to craft it.

Upon crafting the tool, various GND data is copied over from the parts onto the new tool:
* `"BarrelItem"` - The `stringID` of the barrel part
* `"BodyItem"` - The `stringID` of the body part
* `"StockItem"` - The `stringID` of the stock part
* `"upgradeLevel"` - If a part(s) has a upgrade tier on it, it is applied to the tool
* `"BarrelBonus"` - The bonus of the barrel part (optional)
* `"BarrelBonusValue"` - The value of the barrel bonus (optional)
* `"BodyBonus"` - The bonus of the body part (optional)
* `"BodyBonusValue"` - The value of the body bonus (optional)
* `"StockBonus"` - The bonus of the stock part (optional)
* `"StockBonusValue"` - The value of the stock bonus (optional)

When a tool goes to calculate it's stats, it pulls from these keys.
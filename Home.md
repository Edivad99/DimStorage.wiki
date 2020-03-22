

# DimStorage's guide

First of all I wanted to **thank you**, if you are on this page it means that you are curious about how **DimStorage works**.

Before we begin, I remind you that the only place where you can find DimStorage is the [CurseForge](https://www.curseforge.com/minecraft/mc-mods/dimstorage) site. If you had to download the mod from another site, it is **likely** that the .jar file has been modified.

## Supported version
Currently the supported versions are:
- 1.14.4 (LTS version of Forge)
- 1.15.2

# Dimensional Chest
DimChest is a **technological** version of the ender chest, with additions that take it to a higher level.
As soon as you open its GUI you will notice that it has a grid with slots. On the right is a pop-up **configuration panel**.
The available operations are as follows:
- A button to select **who is the owner** of the chest. If the button shows **public** it means that all players can open that chest, if it **shows your name** it means that only you can open it.
- There is a text field, which represents the **frequency**, where you can put a **number** from 0 to 999, defualt is 1.
- There is the possibility to set if the chest should be **locked**, this means that if it is set to Yes, and under the DimChest there is a hopper it will not be able to extract the items (this also applies to AE2/RS imports or servo).
- The fourth button, if enabled, allows you to **collect** all the items in the **inventories** in a 3x3 area (by default). **Items in the player's inventory will not be taken!**
If you want to use this feature to take items on machines like Thermal/Mekanism, be sure to set the output face of the machine **downwards**.

![](https://media.forgecdn.net/attachments/277/258/2020-01-31_17.png)

## Other information

In DimChest there is an **LED** that changes **color**, this color changes according to the settings that have been configured in the chest, according to an order of importance.
DimChest can emit a **redstone signal** based on how many items are inside.

# Dimensional Tablet
Once you have finished crafting your DimTablet, in order to use it you will need to **connect it** to DimChest.
If the DimChest is set to a **private frequency**, and you connect the DimTablet to that DimChest then your DimTablet can **only be used by you**!
The DimTablet (when enabled) can **take** the items in your inventory and **move** them with extreme speed inside the DimChest connected to your DimTablet.

# Config file

Inside the config folder there is a file called **dimstorage-common.toml**, you can configure the following settings:
- Allow players to change the DimChest's frequency
- Allow players to make DimChest private
- The diameter for the DimChest collecting function
- The regular expression to take items from the player's inventory with the DimTablet
## Small suggestion for regular expression
The regular expression present by default is this:

    ^.*_ore.*|diamond|redstone|emerald|cobblestone|coal|lapis_lazuli
    
Each **|** indicates an OR condition, in this case all items containing "_ore", diamond, redstone etc. will be taken from the player's inventory.
Of course, the regular expression can be customized as you wish.

# Upcoming additions
- Dimensional Tank (to transport liquids)
- An easier way to select which items are to be picked up by the player's inventory
- Dimensional Gas Tank (to transport gases)

***

***

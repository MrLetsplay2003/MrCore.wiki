# GUIUtils
GUIUtils is a class for the easy creation of complex GUIs.
All the GUI actions are handled by MrCore and do not have to be fetched manually.
It still provides full access to the events fired by Spigot

## Creating a basic GUI
### GUIBuilder
To create a GUI you need a GUIBuilder.<br>
You can either use the constructor which takes the number of rows (1 - 6)
```java
GUIBuilder builder = new GUIBuilder(title, rows);
```
or the one which takes an InventoryType (beware, not all InventoryTypes may work!)
```java
GUIBuilder builder = new GUIBuilder(title, type);
```
title is just the title of the inventory. You can set this to whatever you want.<br>
All the steps after this are exactly the same for both one of these methods.<br>
### GUIElement
GUIElements are basically the core to make interactive GUIs.<br>
You can add an element as simple as saying
```java
builder.addElement(slot, new StaticGUIElement(itemStack));
```
though that just adds a non-clickable element with the fixed ItemStack `itemStack`<br>
<br>
To add a flexible, interactive element to the builder, you can use
```java
builder.addElement(slot, new GUIElement() {

    public ItemStack getItem(Player p) {
      // Here you need to return an ItemStack for that specific player
    }

  }.setAction(new GUIElementAction() {

    public void onAction(GUIElementActionEvent event) {
      // Here you can handle the onClicked event
      // You can also access the underlying InventoryClickEvent if you need to
    }

  });
```
You can also add an action to a StaticGUIElement
### Building the GUI
To actually use the GUI, you need to build the GUI using
```
GUI gui = builder.build();
```
You can save this GUI instance to a variable as it doesn't need to be rebuilt every single time (in normal cases at least).
### Opening the GUI to a player
You can open a built GUI to a player (convert it into a bukkit Inventory) by calling
```java
gui.getForPlayer(player);
```
Every subfunction to make the GUIElements into ItemStacks will be passed this player. This also means that you don't have to pass one if you don't rely on it being given to you<br>
<br>
And that's pretty much it (for the single page GUI at least). Now you can create a really complex GUI with just a few simple function calls
## Multi page GUIs
(Documentation coming soon)
# Introduction
Inside of the plugin's folder, you'll find another folder called "menus". That's where all of your menu files should be. It is empty, of course, if you haven't made any menus.
<br> <br>
The first step in making a menu is creating a file inside the menus folder. Create a new text file and rename it to your menu's name. Make sure the file's name ends with `.yml` (you won't see this in-game). 
<br> <br>
Examples of a **valid** file name: `information menu.yml`, `Kits_Menu.yml`, `WEAPONS-menu.yml`, `warps.yml` <br>
Examples of an **invalid** file name: `information menu`, `kits_menu yml`, `weapons-menu. yaml`, `warps.yml menu`

# Writing a Menu File
Once you made your file, open it with your preferred text editor to start writing in it. Don't use Windows' default notepad program or Microsoft Word because they're not fit to doing what we need to do. A few popular text editors that you can use are: `notepad++`, `atom`, `sublime`.
<br> <br>
The format that is used for making menus is YAML (or yml). This format is used a lot for plugins' config files so you probably know how to use it but if you don't, go learn it and return to this wiki.

# Objects and Components
To understand what we can do inside a menu file better, let's define "types" of objects that we can write inside our menu files: <br>
_Fields that you must include are marked with a **. The others are optional._

## Item Objects:

### Static Item:
This object is a normal item. We can set its type, name, lore, amount, etc... An item can have the following fields: <br>
`material` **: The type of the item. If your server uses an older version of Minecraft, you can also define the durability of the item <br>
`amount`: The amount of the item. If you don't include this field, the item's amount will be set to 1. <br>
`name`: The name of the item. If you want to use the vanilla name of the item, don't include this field. <br>
`lore`: The lore of the item. If you don't want lore, don't include this field. <br>
`glow`: When this field is set to true, the item will glow. The default value is false. <br>
`unbreakable`: When this field is set to true, tools will hide their durability bars. The default value is false. 
<br><br>
Example
```
material: RED_STAINED_GLASS_PANE # In older versions, replace this with STAINED_GLASS_PANE:14
name: "&cClose Button"
lore:
  - ""
  - "&7Click to Close"
```

### Animated Item:
This object is an animated item. We can add as many frames as we want and we can adjust the speed of the animation. <br>
`frames` **: A list of static items that will act as frames. <br>
`ticks`: The delay in ticks between each frame. The default value is 5. 
<br><br>
Example:
```
ticks: 3
frames:
  - material: PINK_STAINED_GLASS_PANE
  - material: MAGENTA_STAINED_GLASS_PANE
  - material: PURPLE_STAINED_GLASS_PANE
  - material: MAGENTA_STAINED_GLASS_PANE
```

## Menu Component Objects:

### Button:
This is a clickable component that is displayed as an item. When clicked, it can execute actions and commands. <br>
`position` **: The position of the button inside the current canvas. It can either be a slot or `x, y` values. <br>
`item` **: The appearance of the button. It can either be an item or an animation. <br>
`action`: The action that the item will perform when clicked (more information below). <br>
`permission`: The required permission to press this button. <br>
`no-permission-message`: The message that'll be displayed when the clicker doesn't have permission. <br>
`sound`: The sound that is played when the button is clicked. <br>
`no-permission-sound`: The sound that is played when the clicker doesn't have permission. <br>
`commands`: The commands that the console will execute when the button is pressed. <br>
`sudo`: The commands that the clicker will execute when the button is pressed. 
<br><br>
Example:
```
position: 4, 2
item: my-custom-golden-apple-item
sound: BLOCK_NOTE_BLOCK_HARP 10 1
commands:
  - eco take %name 100
  - msg %name &aYou bought a golden apple for $100!
```

## Canvas:
This component can contain other components inside of it. Please note that all of the components inside a canvas will move based on the canvas' position. <br>
`type: CANVAS` **: You must include this to make the system know that your object is a canvas. <br>
`position` **: The position of the button inside the current canvas. It can either be a slot or `x, y` values. <br>
`components` **: A list of the canvas' components.
<br><br>
Example:
```
type: CANVAS
position: 0, 0
components:
  - type: BUTTON # You don't have to state the type of a button
    item: my-custom-item
    position: 4, 0
  - type: CANVAS
    position: 0, 1
    components:
      - type: BUTTON
        item: my-custom-item
        positions: [0, 1, 2, 3, 4, 5, 6, 7, 8]
```

## List Component:
Similar to canvases, lists hold components inside of them, but in the form of a list that you can scroll through (like switching a page or scrolling down on a list of items). <br>
`type: LIST` **: You must include this to make the system know that your object is a canvas. <br>
`position` **: The position of the button inside the current canvas. It can either be a slot or `x, y` values. <br>
`components` **: A list of the canvas' components. <br>
`slots` **: The list's slots. <br>
`tag`: Used to assign buttons to scrolling actions.
`scroll`: How many components should be skipped when scrolling through the list. If you leave this empty, it'll set to the number of slots, creating a "book" effect. <br>
`loop`: Should the list loop through its components. 
<br><br>
Example:
```
type: LIST
position: 0, 0
components:
  - item: my-first-item
  - item: my-second-item
  - item: my-third-item
slots: [0, 1, 2, 3, 4, 5, 6, 7, 8]
scroll: 1
loop: true
```
<br><br>
These are all of the components that we can use to make a menu.

# Actions
Let's talk a little more about buttons. We can assign buttons to perform certain actions when clicked. The list of actions is very limited but can be expanded with additional plugins. <br>
The most common action is the `exit` action. It closes the inventory when the button is pressed. <br>
There are two more functions that are used for scrolling lists. To make a button perform a scroll action, your list must include a tag. You can set the tag to whatever you want. Once you have a tag, you can set the button's action to `<tag>-forward` or `<tag>-backward` to scroll forward and backward in your list.

# File Structure
All menu files must follow structure:
```
<Inventory Information>

<Items and Animations>

<Menu Components>
```

## Inventory Information
The first part you should do when making a menu is defining the inventory. We can do it by including these fields: <br>
_Fields that you must include are marked with a **. The others are optional._ <br>
`title` **: The title of the menu. <br>
`rows` **: The number of rows inside the menu. <br>
`open-previous`: Should the previous menu open when this one is closed. <br>
`open-sound`: Plays when the menu opens. <br>
`close-sound`: Plays when the menu closes. <br>
`switch-sound`: Plays when switched to another menu. 
<br><br>
Example:
```
title: "&8&lMy Menu"
rows: 4
open-previous: true
open-sound: BLOCK_NOTE_BLOCK_HARP 0.5 2
close-sound: BLOCK_NOTE_BLOCK_HARP 0.5 1
switch-sound: ITEM_BOOK_PAGE_TURN 0.5 1
```

## Items and Animations
This segment includes all of the items and animations that you will use in your menu. All of the items must be listed under the word `items` and they all need to have a key. <br>
Example:
```
items:
  information-item:
    material: BOOK
    name: "&9Information"
    glow: true
  exit-button: # This is a key
    material: RED_STAINED_GLASS_PANE
    name: "&cClose Menu"
    lore:
      - ""
      - "&7Click to Close"
  animated-footer: # This is a key
    ticks: 3
    frames:
      - material: PINK_STAINED_GLASS_PANE
      - material: MAGENTA_STAINED_GLASS_PANE
      - material: PURPLE_STAINED_GLASS_PANE
      - material: MAGENTA_STAINED_GLASS_PANE
```

## Menu Components
This is where you finally get to design your menu. The first thing you need to do is make the main canvas. You don't need to specify a position or a type this time. <br>
Example:
```
canvas:
  components:
    - position: 4, 1
      item: information-item
      action: exit
      sudo:
        - help
    - type: CANVAS
      position: 0, 3
      components:
        - positions: [0, 1, 2, 3, 5, 6, 7, 8] # This is an alternative way to specify multiple positions
          item: animated-footer
        - position: 4
          item: exit-button
          action: exit
```

# Example
Let's take the segments from the previous section and put them together in one file:
```
title: "&8&lMy Menu"
rows: 4
open-previous: true
open-sound: BLOCK_NOTE_BLOCK_HARP 0.5 2
close-sound: BLOCK_NOTE_BLOCK_HARP 0.5 1
switch-sound: ITEM_BOOK_PAGE_TURN 0.5 1

items:
  information-item:
    material: BOOK
    name: "&9Information"
    glow: true
  exit-button:
    material: RED_STAINED_GLASS_PANE
    name: "&cClose Menu"
    lore:
      - ""
      - "&7Click to Close"
  animated-footer:
    ticks: 3
    frames:
      - material: PINK_STAINED_GLASS_PANE
      - material: MAGENTA_STAINED_GLASS_PANE
      - material: PURPLE_STAINED_GLASS_PANE
      - material: MAGENTA_STAINED_GLASS_PANE

      
canvas:
  position: 0
  components:
    - position: 4, 1
      item: information-item
      action: exit
      sudo:
        - help
    - type: CANVAS
      position: 0, 3
      components:
        - positions: [0, 1, 2, 3, 5, 6, 7, 8]
          item: animated-footer
        - position: 4
          item: exit-button
          action: exit
```
This is the result: <br>
<p align="center">
  <img src="https://media.giphy.com/media/RN7fpFW5BLM18wtyUB/giphy.gif">
</p>

# Next Step
Congratulations, you made your first menu! The next page will teach you how to open it in-game!

<h2 align="center">[[Next Page|Commands and Permissions]]</h>
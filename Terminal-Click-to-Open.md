

# Macros
Included with Terminal are two macros `Open Terminal for all users` & `Open Terminal for specific user`. 

## Why?
If you want to open a Terminal window from sources other than the typical token movement I recommend using macros

## How?
> [!IMPORTANT]  
> Macro arguments are not yet supported in Foundry. Meaning you will have to rely on a module called [Monk's Active Tile Trigger](https://foundryvtt.com/packages/monks-active-tiles) (MATT). This guide will assume you have this module installed.

![](https://github.com/CodaBool/terminal/blob/main/img/macros.jpg?raw=true)

The two macros do exactly what you'd expect from their name. The key difference for this guide is in what information is __required__ to run them. Both require the `Tile UUID`. `Open Terminal for specific user` requires one additional piece of information, the `User UUID`.

# How to Run a Macro with arguments

> you need MATT module enabled

1. Go to the triggers tab and edit the `When` from `Enter` -> `Click` (I think Enter might no longer be the default, disregard this step if you don't see it set to `Enter`)

![](https://github.com/CodaBool/terminal/blob/main/img/when_click.jpg?raw=true)

2. Go to the Actions sub-tab and add a new action of `Run Macro`

You should import the macros from the compendium. They can be found under `Terminal Macros`. Use the Import All button after right clicking on them

![](https://github.com/CodaBool/terminal/blob/main/img/import.jpg?raw=true)


> [!WARNING]  
> It is possible to directly map to the macro in the compendium, without importing. However, when Terminal updates these macros they change name (the version is in the name). Meaning the macro it expects will no longer exist. Instead import the macros and Terminal will automatically tell you if there is a new macro version available. Just make sure to go back and update the trigger with the new macro version.

Now in MATT use the crosshair icon button in MATT to select the macro (you'll need to open the macro directory and click on it there). 


![](https://github.com/CodaBool/terminal/blob/main/img/macro_link.png?raw=true)

3. Supply your chosen macro with arguments. What arguments depends on the behavior you want (click to expand the sections below).


<details>
  <summary>Open for all users</summary>
<br/>

> this macro requires only the Tile UUID for the `Args` value

### How to get the Tile UUID
Open the tile config for the Tile that has a Terminal associated with it. Click the `Copy Document UUID` icon in the top of the window. This will copy the UUID value into your clipboard. Paste this into the `Args` field


</details>


<details>
  <summary>Open for one user</span></summary>

<br/>
> this macro requires __two__ values in the `Args` field. The `Tile UUID` and the `User UUID`

### How to get the Tile UUID
Open the tile config for the Tile that has a Terminal associated with it. Click the `Copy Document UUID` icon in the top of the window. This will copy the UUID value into your clipboard. Paste this into the `Args` field

### How to get the User UUID
Right click on the user

![](https://github.com/CodaBool/terminal/blob/main/img/user_config.jpg?raw=true)

Then click on the UUID button at the top right of the window

![](https://github.com/CodaBool/terminal/blob/main/img/copy_user_uuid.jpg?raw=true)

> to supply two arguments for MATT, you must separate the values with a __space__ (this is different than how Terminal takes multiple arguments, there a comma is used to delimit values)

</details>




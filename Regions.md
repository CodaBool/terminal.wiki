# Combining Scripts & Regions
> requires Foundry V12+

## Creating Mulitple Secure Shell targets for one Terminal
This will create a one-to-many relationship of Terminals. You'll need to create a new Region. Keep the Region in an area players can't get to, it will only be used for scripting. Then create a "Run Script" Behavior. For an example see the screenshot below. I created 2 Run Script Behaviors and renamed them to "Open Terminal 1" and "Open Terminal 2". I have the code later which you'll want to enter for each Behavior.

![](https://img.itch.zone/aW1nLzE4MzEwMzQ4LnBuZw==/original/2PVyAh.png)

You'll want to have each of your behaviors use a separate "Subscribed Event". For mine I used "Token Enters" & "Token Exits".


Now we need to link these Event Behaviors to the parent Terminal. Open the tile config for your main Terminal tile. Then open the Trigger Regions window (see screenshot below of the opened window). Add the new Region. You'll want to add it multiple times (since I'm only linking two Terminals, I'll add that same Region twice).

Then to finish the link, we need to edit the "Simulated Event" field to match, one to one, with those Behaviors we created.  So, for me that's the "Token Enters" & "Token Exits" events.



![](https://img.itch.zone/aW1nLzE4MzEwMzUwLnBuZw==/original/2P6nIc.png)

> What this does is every Region that's added here will become a button in the main Terminal. The button will simulate your chosen Region event. This trigger all Behaviors that are subscribed to that event (in our case it's one-to-one). Since the Behaviors are script Behaviors this runs the code you have in the Run Script field. 

Now, that everything is linked let's go back to your "Run Script" Behavior. You need to actually define the code to run, edit your Behavior's Script field to have the following:

```js
const TILE_UUID = "PUT_YOUR_TARGET_TILE_UUID_HERE"

const terminalOpen = Array.from(foundry.applications.instances.values()).find(a => 
  TILE_UUID === a.context?.tuid
)

if (!terminalOpen) {
  new Terminal(TILE_UUID).render(true)
}
```

Replace the TILE_UUID variable with any one of the target child Terminal's UUID. That finishes one Behavior's "Run Script" but we want to have multiple. For each child Terminal you want to link, update the TILE_UUID each time and paste your code into a different "Run Script" Behavior.

That should be it. There are only a few extra considerations. This bypasses validation on your Terminal settings. This bypasses the initial Item and Skill checks (password should still work).

Eventually I'm sure Foundry will support running Macros with arguments from Regions and this will be simpler but that isn't happening anytime soon (V13 prototype does not have support for it).
# Puzzle Locks
> there is support for [puzzle locks](https://foundryvtt.com/packages/puzzle-locks)

There are puzzle locks you can associate with actors, items, journals, pages, walls and tiles. The functionality with items and actors has no conflicts with Terminal. However, walls, pages, tiles and journals have some overlap with how Terminal works. As such you will have to follow the guide here to have the two modules place nice.

## Page
The recommended approach to lock a Journal page behind a puzzle is to follow this outline. Your page sheet will need the following configured inside its puzzle lock configuration window.

- must be locked
- must have the upcoming unlock macro
- must set the unlock permissions to Observer or higher

The following must be done inside the Journal you have associated with the Terminal:

- must include a UUID link to the puzzle locked page inside an observable page
- must have the locked page set to "limited" ownership for all players

If you do these then you will have an integrated puzzle. Now let's get into the details on how to achieve the outlined requirements

### Puzzle Config
> Here is an example puzzle config

![puzzle config](https://raw.githubusercontent.com/CodaBool/terminal/main/img/highlight_config.webp)

> Use the copy button on this code block
```javascript
game.socket.emit('module.terminal', { action: "puzzle", uuid: object.uuid, uid: user.id })
```

### Journal
> Here is an example format for how UUID links can be created. Don't copy what I have here, just use it as a guide for how to format your link. To help find the values click the top left corner of a configuration window. This will copy its UUID. 

![uuid creation](https://raw.githubusercontent.com/CodaBool/terminal/main/img/link.webp)

```javascript
@UUID[JournalEntry.YOUR_JOURNAL_ID_GOES_HERE.JournalEntryPage.YOUR_PAGE_ID_GOES_HERE]{placeholder text}
```


> Set the locked page to the correct permission of "limited"


![permission](https://raw.githubusercontent.com/CodaBool/terminal/main/img/perm.webp)

. This will send out a socket event which will regenerate the buttons on the Terminal. There is also some helper minimize and maximize calls to the Terminal. Since puzzles get rendered at a lower layer than Terminal.

### All done
Now a player can click on the UUID link which will begin the puzzle. Once they complete it their Terminal buttons get regenerated with the new page they have unlocked.


## Tile
enter one of these two into the unlock macro

### for all connected non-GM users
```javascript
for (const user of game.users.filter(u => u.active && !u.isGM)) {
  game.socket.emit('module.terminal', { action: "render", tid: object.id, uid: user.id })
}
```

### for only the user that unlocked it
```javascript
game.socket.emit('module.terminal', { action: "render", tid: object.id, uid: user.id })
```

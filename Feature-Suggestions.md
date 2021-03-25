So given the original production timeline for this project, the main priority should be bug fixes (memories of frantically updating and fixing the game hours before the demo makes me smile :D ). However, if someone finds the time or the desire, I wanted to document some features we might consider adding:

### Towers:
* **Missile Launcher** -- Fires a homing projectile at selected targets
* **Multiple Prioritization Options** -- Look at line 49 of revelations/client/src/engine/systems/controlTowers.js, there is some architecture already in place to implement this. Would not be super difficult, but would require updating some of the UI systems

### User Controls:
* Allow the user to preset tower rotation before waves by clicking on a tower to select it, having the tower follow the mouse position, and then when deselected stop tracking the mouse.

### Back End:
* Track scores and leaderboards

### User Experience/Game Design:
* Track stats like damage, creeps killed, money accumulated, etc.
* Preload assets to prevent bugs on page load
* Implement random waves to allow indefinite gameplay

### Accessibility:
* Update controls and UI systems to function properly on iphone
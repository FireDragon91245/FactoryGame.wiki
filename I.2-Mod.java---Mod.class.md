# I.2 Mod.java / Mod.class
## Sample Code
```java
package Packages.[Your Mod Name];

import GameContent.PackageCore;

import java.awt.*;

public class [Your Mod Name] implements PackageCore {

    @Override
    public void frame(Graphics g) {
      //Frame updates here
    }

    @Override
    public void tick() {
      //Tick updates here
    }

    @Override
    public void initialize() {
      //Package and game initialisation here
    }

}
```

## Usage
You can do anything in that file your mod wants to do.\
Note: for tick and frame updates youre need to enable them in the Mod.json, they are disabled by default to save performance\
**Note:** initalize gets caled after all packages finsihed loading but may be caled before other packages finished initializing and also initalize  gets caled before the tick and item loop begins -> mybe dont depent on other mods or the core game STUFF MIGHT NOT BE LOADED
## Note
**This will not stay the only file for code execution there will come events (key, mouse, game)**\
**There will ase come code execution for custom In game actions (Item system, interactions, etc)**

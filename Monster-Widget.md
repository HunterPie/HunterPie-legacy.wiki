# Monster Widget

This widget shows monster current health, total health, size crown, monster name, weaknesses. It can be disabled or enabled at any time.

![Monster widget](https://i.imgur.com/bVB6AHw.png)

## Widget components
### Crown
If the monster has any size crown, it will be shown by the side of it's name in the overlay. This component **cannot** be disabled.
![Crowns info](https://i.imgur.com/dNvrHjN.png)

### Health bar
As the name says, it shows the monster health. When the monster is enraged, the health bar color will start blinking. This component **cannot** be disabled.

### Weakness
It's under the monster's health bar, it's shown in the order from most effective to less effective (up to different 2 elements). This componenet **can** be disabled separately from the monster widget.
> **Note:** The weakness shown is only for the normal version, so if the monster has an alternative weakness (e.g Barroth when covered with mud) it will still show the normal weakness.

### Animations
Animations are played in certain times, they cannot be disabled at the moment
#### Enrage
When the monster become enraged, the health bar will start blinking and a red eye will start pulsing next to the monster's name.

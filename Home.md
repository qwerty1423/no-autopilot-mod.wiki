# How to use the autopilot mod

very much wip?

## Using autopilot

Press the `=` (equals) key to engage the autopilot at the current altitude. The HUD will show something like this:
```
FUEL
01:23
1000 km
A: 3872 40 0
```

This means that the plane will maintain an altitude of around 3872 m. 

Use the `[` and `]` keys to set target roll. Nonzero bank angle will result in a turn. For example:

`A: 3872 40 30`

This will result in a banked turn to the left. If you turn right, it goes negative. To reset the roll angle, press the `'` (quote) key.

If you want to change your altitude by a large amount, you can press/hold the left or right arrow key. Each press of the left or right arrow key will (by default) increase/decrease your altitude by 100 m. Holding the button will rapidly change the target altitude.

`A: 9972 40 30`

You may notice that your climb rate is not very fast. If you wish to increase/decrease your climb rate, you can do so with the PgUp and PgDn keys.

`A: 9972 100 30`

If you want to change altitude by a small amount, you can use the up/down arrow keys. By default, they change the target altitude by 0.1 m (again you can hold down the key).

`A: 10000 100 30`

Your plane will now fly at ~10000 m in a circle until its fuel runs out.

## Auto-GCAS

The GCAS will warn you 20 seconds before a collision, and pull up 1 second before collision is unavoidable at a 5g pull up by default. It usually pulls up a bit stronger than the setting at the moment, probably because of the badly tuned PID. It will stutter a bit because of this.

Also, I find GCAS makes my manual sea skimming worse, so you should probably disable it using the `\` (backslash) key if necessary.

You can also make it default to off when spawning/respawning in the mod options:

<img width="669" height="109" alt="Image" src="https://github.com/user-attachments/assets/66325d8b-01a9-437a-8b99-f5d87c4aedb1" />

 if you want to hide the GCAS OFF message, then i guess just set the warning colour to some transparent colour.

## Adjusting PID

If the Vortex or Ifrit are unstable at high altitude, simply lower the angle p term. I already lowered it from 0.03 to 0.01 after the 0.32 update though, so maybe something else will be the cause of your issue.

You can also mess around with the other PID controllers if you want.

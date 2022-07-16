# General

Tempad also has several configuration options for the rendering of the tempad and timedoor. These things can be configured by changing fields in `tempad_client.json`

## Timedoor Rendering

By setting the option `"timedoorFancy"` to false, it will make the renderer turn from the rendering in the first image to the rendering of the second image. There have been reports that a number of mods are incompatible with the rendering shown in the first image, such as Create, Immersive Portals, and MineColonies. If you load Tempad the first time with any of these mods, it will automatically generate a client config that has `"timedoorFancy"` set to false. You can, of course, set it to true and it will set the fancy rendering to be true again, but this is meant to help pack devs who might not be aware of the rendering issues. However, no matter what you do, the mod will always disable fancy rendering if you use fabulous graphics, as the timedoor does not render on fancy graphics

**Please note! If you run into a mod that has incompatible rendering with Tempad, *please* let me know by making an issue report so I can add it to the list of incompatible mods.**

Fancy rendering

![image](https://user-images.githubusercontent.com/83074853/179367658-b2c994dd-cafe-420c-aeac-35a7c3c1a9a4.png)

Not-Fancy rendering

![image](https://user-images.githubusercontent.com/83074853/179367676-fb0e350b-ebdb-4d89-9ce0-c854783bb0f7.png)

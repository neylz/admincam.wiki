Since Minecraft 1.16, the game allows the addition of new dimensions called "custom" that can be created via datapacks.
To support this feature, it is possible to add support for these dimensions to our AdminCam datapack.
You can also add the dimensions that a mod adds to you.

# Tutorial

To add support for custom dimensions, you have to modify two files. They can be found at this path: `/data/admincam/functions/settings/`. You may need to unzip the datapack first.
You find two files :
![](https://i.imgur.com/25sbKcS.png)


## First File
Let's start with the first one, `dimensions.reloadtp.mcfunction`. Open it in an editor, I personally use VSCode with Data-pack Helper Plus extention form [@SPGoding](https://github.com/SPGoding).

You now have this:

![](https://i.imgur.com/XaOp4jQ.png)

You will need to modify `namespace:custom_dimension` with the [namespace](https://minecraft.fandom.com/wiki/Resource_location#:~:text=A%20namespace%20is%20a%20domain,have%20a%20function%20named%20start%20.) of the datapack or mod adding the custom dimension in place of `namespace`. In place of `custom_dimension` write the name of the dimension.

![](https://i.imgur.com/m9LoC5e.png)

You should get something like this:

![](https://i.imgur.com/0nuPa7T.png)

*(Get the datapack from [@BrackenStrike](https://github.com/BrackenStrike))*

## Second File

Now, open the second file, `dimensions.save.mcfunction`.
As in the first, in the second compartment, modify `namespace:custom_dimension` in the same way. In order to get something similar to :

![](https://i.imgur.com/LFY6kyz.png)

## Warning !
### The dimensions must be written in the same order in both files!
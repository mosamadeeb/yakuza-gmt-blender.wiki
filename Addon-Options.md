This article explains all the options that can be changed in the addon.

***

## Importer Options

![image](https://user-images.githubusercontent.com/52977072/174430114-1c715b26-03f6-40fc-8b5e-133f82bfa182.png)

These are the option descriptions you can see in Blender when hovering over an option:

- **Target Armature**: The armature to use as a base for importing the animation. This armature should be from a GMD from the same game as the animation.

- **Merge Vector**: Merges `vector_c_n` animation into `center_c_n`, to allow for easier editing/previewing. This option should not be disabled.  Does not affect Y3-5 animations.

- **Is Auth/Hact**: Specify the animation's origin. If this is enabled, then the animation should be from `hact.par` or `auth` folder. Otherwise, it will be treated as being from `motion` folder. Needed for proper vector merging for Y0/K1. Does not affect Y3-Y5 or DE. Does not affect anything if **Merge Vector** is disabled.

***

## Exporter Options

![image](https://user-images.githubusercontent.com/52977072/174448260-33dc0a85-9305-4c3f-b1f5-b8a588d566d6.png)

These are the option descriptions you can see in Blender when hovering over an option:

- **Action**: The action to be exported.

- **Armature**: The armature which the action will use as a base.

- **Game Preset**: Target game which the exported GMT will be used in. Available options:

![image](https://user-images.githubusercontent.com/52977072/174451274-53f376a2-3e87-4daf-bb6a-fd9a7e7c20c7.png)

- **GMT File Name**: Internal GMT file name.

- **GMT Animation Name**: Internal GMT animation name.

- **Split Vector**: Splits `vector_c_n` animation from `center_c_n`, to more closely match game behavior. Will clear existing `vector_c_n` animation from the action. Does not affect Y3-5 animations.

- **Is Auth/Hact**: Specify the animation's origin. If this is enabled, then the animation should be from `hact.par` or `auth` folder. Otherwise, it will be treated as being from `motion` folder. Needed for proper vector splitting for Y0/K1. Does not affect Y3-Y5 or DE. Does not affect anything if **Split Vector** is disabled.

***

## Addon Preferences

You can see this panel by going to the Addons tab in Blender: `Edit -> Preferences -> Addons`. If you don't see the addon preferences, you can search for them by typing `Yakuza GMT` in the search bar in that tab.

![image](https://user-images.githubusercontent.com/52977072/174449241-d1850f1f-5cb7-4607-a78d-cf1587cc6dc8.png)

### Addon Updater Preferences
In this panel, you can check for updates by clicking on the left button, or open the releases webpage by clicking on the right button. If an update exists, you can click the left button again to install the new update. After the update is done, you should restart Blender to reload the addon.

If **Auto-check for Update** is enabled, then the addon will check for updates once a day at most, whenever Blender is opened. The check runs in a background thread, which means it won't affect the performance of Blender while you're using it.

If an update exists, you will see a pop up giving you notice about the new update, with options to either **install** the new update, **ignore** it completely, or **defer** it to later time. If you don't want to update immediately but want to see the pop up again next time you open Blender, you should choose **defer**.

Here's how the pop up looks like:

![image](https://user-images.githubusercontent.com/52977072/174451783-24588f5e-6315-43d9-aae4-b3adbc8bdaca.png)

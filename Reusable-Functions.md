### Welcome to the Epoch wiki!

If you are a mod or community developer, we're sure you'll find an interesting function or two for your project here.

# GUI functions

## Generic
[Epoch_getIDC](https://github.com/EpochModTeam/Epoch/tree/release/Sources/epoch_code/gui/scripts/Epoch_getIDC.sqf) - returns and registers an unused IDC. Pass your control to the function to unregister it (keep it tidy) for reuse.

This is a very simple function for those who prefer creating controls in their dialogs or displays fully dynamically. There are pros and cons to both - creating controls statically (.ext, .cpp, .hpp) files or dynamically (.sqf, .fsm). Biggest pro to dynamic controls being you are not limited by static amount of controls, create and destroy as many as you like. Biggest con being - you are expected to somewhat understand aspect ratios and there's no visual editor, obviously. An example used in Epoch survival mod is the new Dynamic menu (space bar), it's created fully dynamically.List of currently used IDCs are stored in `rmx_var_uniqueIDC `array. An [example video](https://www.youtube.com/watch?v=EXKPgTCEEr4) shows this function in action.

[Epoch_getColorScheme](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/Epoch_getColorScheme.sqf) - returns RGBA in form of array with 4 elements.

Allows designing your GUIs to adapt to player's chosen color scheme under Arma's game settings. Notable example - Epoch's new message system that paints it's background the same color scheme rest of the game uses.

[Epoch_message](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/messaging/Epoch_message.sqf), [Epoch_message_old1](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/messaging/Epoch_message_old1.sqf), [Epoch_message_old2](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/messaging/Epoch_message_old2.sqf)

Simple messaging systems, pass the variable and it will be displayed on the screen. Example videos: [Old1](https://www.youtube.com/watch?v=M0tPSOqA54w), [Old2](https://www.youtube.com/watch?v=4eFH879UuJQ)

[Epoch_dragControl](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/epoch_dragControl.sqf) - Advanced

Allows drag and dropping controls around the screen just like you would with dialogs with movingenable=1 set. Please refer to [Epoch_GUI_rmx.hpp](https://github.com/EpochModTeam/EpochCore/blob/release/Sources/a3_epoch_configs/gui/Epoch_GUI_rmx.hpp) in EpochCore git and look for examples named `rmx_drag_RscActivePicture `and `rmx_drag_RscActivePictureKeepAspect` for event handlers. All of this can be done programatically via SQF, just don't forget to enable the control first (ctrlEnable).

## 2D Control animations
[Epoch_2DCtrlShake](https://github.com/EpochModTeam/Epoch/tree/release/Sources/epoch_code/gui/scripts/animations/Epoch_2DCtrlShake.sqf)

Gives ability to shake a control by utilising an undocumented BIS function ctrlSetAngle with various parameters like speed, amount of shakes and angle.

[Epoch_2DCtrlHeartbeat](https://github.com/EpochModTeam/Epoch/tree/release/Sources/epoch_code/gui/scripts/animations/Epoch_2DCtrlHeartbeat.sqf)

Gives ability to add heartbeat effect to your controls with various parameters. This function is currently used in the new debuff dynamic HUD when debuff reaches the critical level.

## 2D Controls Projected from 3D space
[Epoch_gui3DCooldown](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/worldToScreen/Epoch_gui3DCooldown.sqf) - Demo [Video](https://www.youtube.com/watch?v=jM7UF7OcYAU)

Adds animated circular cooldown with a timer to an object and tracks its movement in 2D space.

If your project requires removing cooldown before it expires, you will need to use a global bool variable and pass it's name in parameters to a function. This way you can remove cooldown externally by simply setting it to false.

[Epoch_gui3DWorldPos](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/worldToScreen/Epoch_gui3DWorldPos.sqf), [Epoch_gui3DModelPos](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/worldToScreen/Epoch_gui3DModelPos.sqf)

Both functions projects and tracks 2D images from 3D space. The difference as names suggest is using world or model space. Worldspace is fastest and safest to use for obvious reasons, but modelspace function offers ability to follow moving objects. [First demo video](https://www.youtube.com/watch?v=UJXwmPxoZpQ) shows worldspace in action and that it can be applied to all objects (if they exist in configs). A [second demo video](https://www.youtube.com/watch?v=xVfa5JPEZkE) shows a good example on how these functions can be creatively utilized, in this case to show the level of damage on hitpoints of vehicles, can be used on units if you're designing some medical system for example.

## 3D controls (advanced)
[Epoch_3DctrlYaw](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/Epoch_3DctrlYaw.sqf), [Epoch_3DctrlPitchYaw](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/Epoch_3DctrlPitchYaw.sqf) 

Both functions are designed for a single purpose - rotate object following mouse movement. This is especially cool for projects that showcases 3D objects (ie inventory system). They were originally designed for Crafting V2, but later replaced with more autonomous rotation system function (Epoch_3DCtrlSpin).

Requirements are simple - create 3D dialog (see my examples in core files) and add placeholder model in config files. Next create a 2D plane (RscPicture), preferably invisible to end user and overlay it on top of your 3D object, make sure to enable it. Read function's description on how to create an event handler to run it. While supported, I would not recommend using EH on object itself as it will only work on fire LOD.

[Epoch_3DctrlSpin](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/Epoch_3DctrlSpin.sqf) - rotates object, use `rmx_var_3dCtrlSpin` boolean to stop rotation. Use `rmx_var_3dCtrlSpin_Vector `integer to change vector (tilt) of rotation.

This function is currently used in Crafting V2 for 3D preview. Since the whole function relies on a single boolean to be disabled, please be wary when using it, especially with multiple objects on screen. Please make sure to always set boolean to false before killing your dialog to avoid RPT errors. This function isn't really "reusable" per say because of this, but it could be a cool addition to your project if used wisely. Alternatively just copy it and make your own variant with it much more safer for your environment.

## Post processing
[Epoch_setRadiation](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/post_process/Epoch_setRadiation.sqf) - creates radiation effect on player.

There are 10 levels of radiation effect that can be set, use 0 to disable the effect.

[Epoch_setDrunk](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/post_process/Epoch_setDrunk.sqf) - creates drunk effect on player.

There are 10 levels of drunk effect that can be set, use 0 to disable the effect.

## Post processing Advanced
You might want to get a PP editor for these. [Mine](https://github.com/raymix/EpochDevLibs) ([Video](https://www.youtube.com/watch?v=mIBvfEsqKpk)) is currently posted to public, but there's no documentation on how to use the mod, but it shouldn't be a problem to launch for experienced developers. I will be releasing it via announcement at some point and the updated version of tool will be available in Epoch tools section.

[Epoch_postProcessCreate](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/post_process/EPOCH_postprocessCreate.sqf)

Makes it easier to create new PP effects without diving into documentation. Just give it name of PP like "filmgrain" and priority (used to order PP layer). Returns handle which is later used to adjust this PP using Epoch_postProcessAdjust, so make sure to call this function from a variable define.

[Epoch_postProcessAdjust](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/post_process/EPOCH_postprocessAdjust.sqf)

Please read the comment section carefully for usage and Arma's default values (you're welcome). Adjust your PP effect using the handle, speed of transformation and an array of the new desired effect.

[Epoch_postProcessDestroy](https://github.com/EpochModTeam/Epoch/blob/release/Sources/epoch_code/gui/scripts/post_process/EPOCH_postprocessDestroy.sqf)

Pass the handle (or array full of handles) to destroy your PP effects created using Epoch_postProcessAdjust.
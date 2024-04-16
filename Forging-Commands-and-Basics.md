## Models Compatible with worldedit: 🖌️
* Copy command: **//copy -e**
* Paste Command: **//paste -ea**

## Creating a Forge Model 🖌️
> First, in game type the following command: **/trigger forge_create**
* Next Right click the **Forge Model** Spawn Egg on ground.

## How update my old models into "NEW"? 📦
> Commands below are for **Forge Model Updating to Lastest version.**
* **/trigger forge_update** - Player, holds old model spawn egg on their selected hand and game does rest provides them with new egg w/ all updated code for performance, speed, and nbt fixes. 

## Forge Tool tips: 🖌️
* If Player, used the command, **/trigger forge_edit_layer**. 
* Then, is holding **"Forge Model Spawn Egg"** or **"Primary, Secondary, or Triad Brush"** custom GUI will show above their hotbar.

## Forge Layers: 📦
> Commands below are for **Forge Layers** displaying by pallete types:
* **/trigger forge_layers set 1** - Defines layers by type, example "**1**" being "**None**". 
* **/trigger forge_layers set 2** - Defines layers by type, example "**2**" being "**Primary Pallete**". 
* **/trigger forge_layers set 3** - Defines layers by type, example "**3**" being "**Secondary Pallete**". 
* **/trigger forge_layers set 4** - Defines layers by type, example "**4**" being "**Triad Pallete**". 

## Forge Add Layer: 💭
* **/trigger forge_add_layer** - Clones current object player editing and saves it duplicates it to edit next object.

## Forge Edit Layer: 💭
* **/trigger forge_edit_layer set [layer]** - Selects Layer Player, wants to edit while in creation mode.

## Forge Layers, Move All Layers By Pallete Type: 💭
> When Player is holding either "**primary**", "**secondary**" or "**triad**" brush and does following below.
* **/trigger forge_axis_x set [value]** - Will move all layers on "**x axis**".
* **/trigger forge_axis_y set [value]** - Will move all layers on "**y axis**".
* **/trigger forge_axis_z set [value]** - Will move all layers on "**z axis**".

## Forge Model Axis 🖌️
> Commands below are for **Forge Axis**
* **/trigger forge_axis_x set [value]** - Moves X axis on model, min is "-20" & max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.
* **/trigger forge_axis_y set [value]** - Moves Y axis on model, min is "-20" & max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.
* **/trigger forge_axis_z set [value]** - Moves Z axis on model, min is "-20" & max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.

## Forge Scaling 🖌️
> Commands below are for **Forge Scale**
* **/trigger forge_scale_x set [value]** - Moves X scale on model max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.
* **/trigger forge_scale_y set [value]** - Moves Y scale on model max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.
* **/trigger forge_scale_z set [value]** - Moves Z scale on model max cap will be "61" (3 Blocks) for each number it moves 0.05 block meters.

## Forge Texturing Palletes 🖌️
> This sets Forge Model pallete, when Player, is editing it only edit that specific model for that texture.
* **/trigger forge_pallete set 1** - Sets forge texture pallete to "**None**".
* **/trigger forge_pallete set 2** - Sets forge texture pallete to "**Primary pallete**".
* **/trigger forge_pallete set 3** - Sets forge texture pallete to "**Secondary pallete**".
* **/trigger forge_pallete set 4** - Sets forge texture pallete to "**Triad pallete**".

## Forge Rotation 🖌️
> Command no, longer rotates whole objects it now functions into forge creation tool.
- **/trigger forge_rotate set [value]** rotates angles on **axis y** max value **360**.
- **/trigger forge_rotate_x set [value]** rotates angles on **axis x** max value **360**.

## Forge Model Angle 🖌️
> New Angle tool which allows players, to specify what angle they want model to be. 
- **/trigger forge_angle_x set [value]** rotates angles on **axis x** min is "-20" & max value **61**.
- **/trigger forge_angle_y set [value]** rotates angles on **axis y** min is "-20" & max value **61**.
- **/trigger forge_angle_z set [value]** rotates angles on **axis z** min is "-20" & max value **61**.

## Forge Model Align🖌️
> New Align tool allows players, easier way of align objects by matching their values.
- **/trigger forge_align_x** sets values **axis z** to match **axis x**.
- **/trigger forge_align_y**  sets values **axis x,z** to match **axis y**.
- **/trigger forge_align_z**  sets values **axis x** to match **axis z**.

## How to stop current selection? 💭
> Commands below are for **Forge Model Selection**
* **/trigger model_sel** - Removes current selected model player currently editing & hides GUI above hotbar.

## Copying & Pasting 📦
> Rendering for coping and pasting takes 0.2 milliseconds less than "1" second in ticks.
* **/trigger model_copy** - Will copy all the layers from model in game and display in chat to copy the render.
* **Paste Brush** - Will paste all the layers from forge model in game and display in chat to render in.

## How to save Forge Model? 📦
> Commands below are for **Forge Model Saving Model**

1. When you finish making your model, ensure you add the final layer using the following command, **/trigger forge_add_layer**.
2. Next, **/trigger model_sel** this will stop allowing to add layers into model.
3. Next, type following command, "**/trigger forge_layers**" It will display list of layers player can edit.
4. Next, with command, "**/trigger forge_edit_layer set [layer]**" Players, can edit layer one at time and define palletes, scale, axis and more.
5. Finally, **/trigger forge_save** - Saves Model into a spawn egg.

## How to add Animations into my model? 📦
> Commands below are for **Model Animations**. The way Player, faces is how animation will toggle.

* **/trigger forge_animation** or **/trigger forge_animation set 1** - Will reset and removal all animation tags.
* **/trigger forge_animation set 2** - Will add "door animation" w/ door opening & closing sound effects. 
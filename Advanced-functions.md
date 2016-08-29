Sometimes, developers might need to be able to organize UI elements in a very precise way. 

This process usually takes lots of time, lines of code, and much effort to make the whole thing work. For these reasons, we decided to introduce some very specific functions that might help.

## place_on_grid

**This function allows to place all the selected UI Controls belonging to a Family on a grid**. You can choose the type of controls that will be placed on the grid (e.g., all the Sliders belonging to a specific Family), as well as choose the characteristics of the grid (height and width of each cell, number of UI Controls on each row).

Let's say you have a Family called `MIXER_FAMILY`, which includes Sliders for volume control and Knobs for panpot. You can place all the Sliders on a grid and leave the Knobs to their default position. The operations on each Type of UI Control are independent. You will have to use place_on_grid twice, once on Sliders and once on Knobs.

You can operate on UI Controls globally by using the constants `ALL_FAMILIES` and `ALL_TYPES` if you need to. By doing so, you could set all the UI Controls belonging to a Family on the grid, or you can set all the Sliders currently existing in the GUI on the grid:

```
on init
create_family(MIXER_FAMILY)
{UI Controls declarations}
place_on_grid(MIXER_FAMILY, SLIDERS, 10, 10, 70, 0, 8) 
{...}
end on
```

Keep in mind that `place_on_grid` overrides any placement made in declaration of each UI Control you are placing on the grid. To make this even more visible, we suggest - when declaring the controls to be placed on the grid - to set to 0 both `x` and `y` positions on these controls. Nothing changes even if these two values are set differently, as their position will be ovverriden: it's just a precaution and a “reminder” inside the script.

If you use `place_on_grid()` in `on init` callback, each UI Control's default position will be overriden too. If you use the function `reset_pos()`, in this case, all the UI Controls will be restored to their original placement on grid.

`place_on_grid(<fam>,<type>,<start_x>,<start_y>,<col_w>,<row_h>,<ctrl_per_row>)`

- `family`	The name of the Family you want to perform actions on
- `type`	Text you want to be displayed on the UI Control.
- `start_x`	Position on X axis of upper-left corner of the FIRST control in the grid.
- `start_y`	Position on Y axis of upper-left corner of the FIRST control in the grid.
- `col_w`	Width of each column.
- `row_h`	Height of each row.
- `ctrl_per_row`	Amount of controls per each row.

## restore_visibility_settings

This function allows to refresh the current visibility settings. Useful especially for testing and debugging purposes. 

`restore_visibility_settings(<fam>)`
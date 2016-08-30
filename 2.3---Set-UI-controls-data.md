Koala features a wide range of functions that can be used to manage every parameter of UI controls.

In this section, we will see how to **set** data.

## set_pos

This function allows the developer to set a specific UI Control's position given X and Y coordinates.

`set_pos(<ui_id>,<x>,<y>)`


## shift_ctrl

This function works similarly to set_pos, but instead of moving the UI Control by giving absolute coordinates, it requires to be fed with offset values. The UI Control's resulting position will be relative to its previous position, plus (or minus) an offset.
`shift_ctrl(<ui_id>,<off_x>,<off_y>)`



## set_ctrl_pic

This function allows the developer to set a specific UI Control's picture (if any).

`set_ctrl_pic(<ui_id>,<picture>)`


## set_ctrl_text

This function allows the developer to set a specific UI Control's text (if available).

`set_ctrl_text(<ui_id>,<text>)`


## set_font

This function allows the developer to set a specific UI Control's text font and alignment (if available).

`set_font(<ui_id>,<font>,<alignment>)`


## set_value

This function allows the developer to set a specific UI Control's value (if available).

`set_value(<ui_id>,<value>)`


## set_visibility

These functions allow the developer to show or hide a specific UI Control given its UI ID. <value> must be replaced either with VISIBLE or INVISIBLE.
`set_visibility(<ui_id>,<value>)`
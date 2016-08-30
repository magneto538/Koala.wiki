When declaring a UI Control, the informations about position, size, value etc. are stored inside arrays in order to be recalled later. You can reset each UI Control's data to the values declared in `on init` callback.

One more thing. When you change any of these settings in `on init` callback using the functions `set_pos`, `set_value` etc., the new value is stored as default. 

The same thing occurs if you perform this action on Families: for example, if in `on init` callback you call `set_family_pos(`), the default positions of all the UI Controls belonging to that Family are updated.

The following values are stored as defaults and can be recalled by the reset_ functions:

* Position X
* Position Y
* Picture
* Text
* Font Type
* Font Alignment
* Default Value
* Default Visibility

## reset_pos

This function allows to reset the UI Control's position to its default.

`reset_pos(<ui_id>)`

## reset_ctrl_pic

This function allows to reset the UI Control's picture to its default.

`reset_ctrl_pic(<ui_id>)`

## reset_ctrl_text

This function allows to reset the UI Control's text to its default.

`reset_ctrl_text(<ui_id>)`

## reset_font

This function allows to reset the UI Control's font type and alignment to their default.

`reset_font(<ui_id>)`

## reset_value

This function allows to reset the UI Control's value to its default.

`reset_value(<ui_id>)`

## reset_visibility

This function allows to reset the UI Control's visibility status to its default.

`reset_visibility(<ui_id>)`
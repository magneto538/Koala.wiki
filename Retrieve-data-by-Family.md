## get_family_ctrl_amount

This function returns the amount of UI Controls belonging to a specific Family.

`get_family_ctrl_amount(<fam>)`

This function has a return value but it's not an inline function, so to use it you have to use the following syntax:

`ui_amount := get_family_ctrl_amount(FAMILY)`

The constant `ALL_FAMILIES` can be used to get the amount of all UI Controls in your project.


## set_family_values and get_family_values

All the values of the UI Controls assigned to a specific Family can be stored in and retrieved from a given array. You will have to pass only the array name to the function. 

Be sure to use a destination array of proper dimensions in order not to lose informations. You will get a Warning from Kontakt in this case.

`set_family_values(<fam>,<array>)`
`get_family_values(<fam>,<array>)`

These are “twins” functions. See the example below.

```
**{Save all the values of a Family inside preset_array}**
on init
{...}
end on
on ui_control (save_preset)
get_family_values(FAMILY, preset_array)
end on
```
```
**{Load all the values of a Family with the values found in preset_array}**
on ui_control (recall_preset)
set_family_values(FAMILY, preset_array)
end on
```

In this case, the array used in both the functions is the same. This is the correct way to use these functions in order to recall the values you expect to.

The constant `ALL_FAMILIES` can be used to perform the action over all the UI Controls.
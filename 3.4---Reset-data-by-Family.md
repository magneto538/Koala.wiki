As it happens for individual UI Controls, **you can reset all the values of Families to their defaults**.

When you change any of these settings in `on init` callback using the functions `set_pos`, `set_value` etc., the new value is stored as default; this remains valid for Families too. So if you use `shift_family()` in `on init` callback, the new values will be set as defaults.

The same thing occurs if you perform this action on Families: for example, if in on init callback you call `set_family_pos()`, the default positions of all the UI Controls belonging to that Family are updated.

The following values are stored as defaults and can be recalled by the `reset_` functions:

- Position X
- Position Y
- Picture
- Text
- Font Type
- Font Alignment
- Default Value
- Default Visibility

## reset_family_pos

All the UI Controls assigned to a specific Family can be reset to their default position.

`reset_family_pos(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.

## reset_family_pics

All the UI Controls assigned to a specific Family can be reset to their default picture.

`reset_family_pics(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.

## reset_family_text

All the UI Controls assigned to a specific Family can be reset to their default text.

`reset_family_text(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.

## reset_family_font

All the UI Controls assigned to a specific Family can be reset to their default font type and alignment.

`reset_family_font(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.

## reset_family_values

All the UI Controls assigned to a specific Family can be reset to their default values (if any).

`reset_family_values(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.

## reset_family_visibility

All the UI Controls assigned to a specific Family can be reset to their default visibility status.

`reset_family_visibility(<fam>)`

The constant `ALL_FAMILIES` can be used to restore the default values for all the UI Controls.
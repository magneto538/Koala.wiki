There are a few advanced functions which allow the Developer to set various properties for specific types of UI Controls.

## UI Menus: add_menu_entry

This function allows the developer to create a menu entry for a specific UI Menu. The order of the entries inside the UI Menu depends on the order of declaration.

`add_menu_entry(<name>,<text>,<visibility>)`

* `name`	UI Menu variable name.
* `text`	Text you want to be displayed on the Menu Entry.
* `visibility`	Hide/show the created menu entry. Can be set either to VISIBLE or INVISIBLE.

## UI Level Meters: set_level_meter_color

This function allows the developer to set the colours for UI Level Meters. 

Each colour parameter must be a 6-character Hexadecimal value (e.g. `FF0000` is Red).

`set_level_meter_color(<ui_id>,<bg_color>,<off_color>,<on_color>,<overload_color>,<peak_color>)`

* `ui_id`	UI Control ID. Can be retrieved using get_ui_id(<variable name>).
* `bg_color`	UI Level Meter Background color.
* `off_color`	UI Level Meter Off-status color.
* `on_color`	UI Level Meter On-status color.
* `overload_color`	UI Level Meter Overload-status color.
* `peak_color`	UI Level Meter Peak-status color.

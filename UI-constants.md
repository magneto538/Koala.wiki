Kontakt comes with a wide variety of predefined system constants. Some of them though, seem to be missing. 

We decided to include them in Koala library in order to help the developer retrieving some standard, widely used values.

## Families and types

When declaring a UI Control with one of `create_...` functions, an ID is assigned to the control itself according to type of Control you declared: Sliders have their own ID, Knobs have their own ID and so on. These IDs are stored in an array: each single UI Control type can be retrieved using `get_type` function (see "Get current UI controls data" section for more info about this function).

Obviously, it is not possible to set a UI Control Type after its declaration (there is no point of doing that).

Here is the list of available UI Control Type IDs. They are pretty self-explanatories. As these are all Constants, can be used in if statements, as arguments in `while` loops etc.


* `ALL_FAMILIES`	Used in Families functions to perform an action over all Families.
* `ALL_TYPES`	Used in Families functions to perform an action over all UI Controls Types.
* `SWITCHES`	Used to perform an action on all the UI Controls of a specific Type.
* `BUTTONS`	
* `KNOBS`	
* `TEXT_LABELS`	
* `PIC_LABELS`	
* `MENUS`	
* `FILE_SELECTOR`	
* `VALUE_EDITS`	
* `SLIDERS`	
* `TABLES`	
* `LEVEL_METERS`	
* `WAVEFORMS`	

The following example will display a different message according to the UI Control Type. In this case, the message will be “This UI Control is a Knob.”.

on init
{...}
if (get_type(get_ui_id(knob_1)) = KNOBS)
message(“This UI Control is a Knob.”)
else
message(“This UI Control is not a knob.”)
end if
end on


## Specific UI Controls constants

* `LEFT`	Text alignment settings for Font-based functions.
* `CENTER`	
* `RIGHT`	
* `VISIBLE`	Visibility settings.
* `INVISIBLE`	
* `LEFT_CH`	UI Meter's left channel ID.
* `RIGHT_CH`	UI Meter's right channel ID.
* `VERTICAL`	UI Meter's orientation.
* `HORIZONTAL`	


## Persistence
* `PERSISTENT`	Set persistence settings in UI Controls declarations.
* `NOT_PERSISTENT`	


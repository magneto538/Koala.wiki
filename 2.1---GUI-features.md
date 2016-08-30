Koala Library features a ton of GUI functions to massively reduce the time you need to spend on scripting for your GUI. 

Here is the list of the features available with Koala Library.


# Initial operations

Before anything can be done to your script, you have a set of functions that need to be declared in order to setup the GUI.

## Create your GUI

This function allows you to initialize Kontakt's GUI by setting its height and wallpaper. Be sure to declare this before anything else in your script, otherwise the GUI will not be initalized.

The lack of this declaration will cause nothing to be displayed on your GUI when you compile your Script to Kontakt.

`create_instrument(<height>,<wallpaper>,<icon>,<title>) `

* `height`	Desired height in pixel. The maximum available height is 540 px. 
* `wallpaper`	Name of .png file you wish to use as wallpaper for your Instrument.
* `icon`	Name of .png file you wish to use as icon for your Instrument.
* `script_title`	Title of your Script.


## Create your first UI Family

Before starting to add UI Controls to your User Interface, you need to create one or more Families. 
Each Family is an ID which allows the developer to **perform mass action over a selected set of UI Controls**. 

It's extremely important to assign UI Controls to proper Families. We will explain how Families work in the next chapter.

In order to create a Family, you have to call the following function in on init callback:

`create_family(<fam>,<id>)`

* `fam`	Desired name for Family (must be unique!)
* `id`	ID of Family (must be unique!)

Now you can assign any UI Control to this Family. 

Keep in mind that **a Family name works exactly as a variable, so the name has to be unique**: neither used by other Families, nor used by constants or variables, otherwise the compiler will return an error message for redeclaration of a constant. 

**Family IDs have to be different too**: you should be even more careful here, as the compiler is not going to return an error message if you declare two Families with the same ID (but you are going to encounter some serious troubles, as you can imagine). Please be careful to avoid this conflict.


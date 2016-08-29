Kontakt comes with a wide variety of predefined system constants. Some of them though, seem to be missing. 

We decided to include them in Koala library in order to help the developer retrieving some standard, widely used values.


## Default values

* `0_dB_12`	0 dB value for knobs with +12 dB max. Equals to 630859.
* `0_dB_24`	0 dB value for knobs with +24 dB max. Equals to 396484.


## Boolean constants

* `ON`
* `OFF`
* `YES`
* `NO`
* `TRUE`
* `FALSE`


# Notes and MIDI CC names

* `!NOTE_NAME[]`	String array containing the name of each note. E.g. `!NOTE_NAME[60] = “C3”`.
* `!CC_NAME[]`	String array containing the name of each MIDI CC. E.g. `!CC_NAME[1] = “Mod. Wheel”`.
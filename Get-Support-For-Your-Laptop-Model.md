# Follow these instructions to see if support for your laptop model can easily be added to the script.
### this needs to be updated for the latest version. I will update soon.


Different HP laptops have different keymaps which identify the LED light that turns on when the system is muted. The commands in the readme are the default commands, as the feedback from the majority of users is that these commands work. However, there are some users who have reported different keymap commands that are needed. If one of the three sets of commands listed below works for you, then the script may not work automatically for you until your model information is added to the script. The commands are:
 ## First Set of Commands:
| Action                   | Command                                                                                                     |
|--------------------------|-------------------------------------------------------------------------------------------------------------|
| To turn on the mute LED: | <code>sudo hda-verb /dev/snd/hwC2D0 0x20 0x500 0x0b && sudo hda-verb /dev/snd/hwC2D0 0x20 0x400 0x8 </code> |
| To turn off the mute LED: | <code>sudo hda-verb /dev/snd/hwC2D0 0x20 0x500 0x0b && sudo hda-verb /dev/snd/hwC2D0 0x20 0x400 0x0</code>  |

## Second Set of Commands:
| Action | Command |
|---------------|-----------------|
| To turn on the mute LED: | <code>sudo hda-verb /dev/snd/hwC0D0 0x20 0x500 0x0B && sudo hda-verb /dev/snd/hwC0D0 0x20 0x400 0x7778</code> |
| To turn off the mute LED: | <code>sudo hda-verb /dev/snd/hwC0D0 0x20 0x500 0x0B && sudo hda-verb /dev/snd/hwC0D0 0x20 0x400 0x7774</code> |

## Third Set of Commands:
| Action | Command |
| -------------- | ----------- |
| To turn on the mute LED: | <code>sudo hda-verb /dev/snd/hwC1D0 0x20 0x500 0x7 && sudo hda-verb /dev/snd/hwC1D0 0x20 0x400 0x1</code> |
| To turn off the mute LED: | <code>sudo hda-verb /dev/snd/hwC1D0 0x20 0x500 0x7 && sudo hda-verb /dev/snd/hwC1D0 0x20 0x400 0x0</code> |

If any of these 3 sets of commands works, but the module does not work for you as written, please open a new issue with the following information:
1) Your complete HP laptop model number
2) Which of the three sets of commands worked for you.

I will try to add support for your model number as quickly as possible.

## Final Note
If you discover that your mute LED light works with different commands, please open a new issue or report the details in Issue #1. These commands can also be added as an option in the script to get it to work for your model.
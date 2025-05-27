# Follow these instructions to see if support for your laptop model can easily be added to the script.

Different HP laptops have different keymaps which identify the LED light that turns on when the system is muted. The commands in the readme are the default commands, as the feedback from most users is that these commands works. However, there are some users who have reported different keymap commands that are needed. If one of these three sets of commands works for you, then the script may not work automatically for you until your model information is added to the script. The commands are:
------------------------------------------------------------------------------------------------------------------------------------------
| To turn on the mute LED: | <code>sudo hda-verb /dev/snd/hwC2D0 0x20 0x500 0x0b && sudo hda-verb /dev/snd/hwC2D0 0x20 0x400 0x8 </code> |
|To turn off the mute LED: | <code>sudo hda-verb /dev/snd/hwC2D0 0x20 0x500 0x0b && sudo hda-verb /dev/snd/hwC2D0 0x20 0x400 0x0</code> |
------------------------------------------------------------------------------------------------------------------------------------------
Or, try this set of commands:<p>
To turn on the mute LED:
<code>sudo hda-verb /dev/snd/hwC0D0 0x20 0x500 0x0B && sudo hda-verb /dev/snd/hwC0D0 0x20 0x400 0x7778</code><p>
To turn off the mute LED:
<code>sudo hda-verb /dev/snd/hwC0D0 0x20 0x500 0x0B && sudo hda-verb /dev/snd/hwC0D0 0x20 0x400 0x7774</code><p>
If any of these 3 sets of commands works, then you should be able to use this hack. HOWEVER: If the first set of commands works, this script should work automatically. If the second or third set of commands works, then the script will not work automatically, and you will need to comment in [Issue #1](https://github.com/username227/MuteLED/issues/1) or in a new issue with your model number so that the script can be updated to include your model.

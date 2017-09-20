# Mouse

**Find mouse devices:**

`xinput list | grep "Mouse" | cut -d"=" -f2 | awk '{print }'`

**Select Left Handed**

`xinput set-button-map id 3 2 1`

**Select Right Handed**

`xinput set-button-map id 1 2 3`

# Keyboard

**Select layout:**

`setxkbmap -layout tr -variant f`

`setxkbmap -layout tr`

**Alternatively:**

`loadkeys tr`

`localectl set-keymap tr`

**Make Sure:**

`xfconf-query -c keyboard-layout -l -v`

> /Default/XkbDisable  true

> /Default/XkbLayout   tr,tr

> /Default/XkbVariant  ,f

`/etc/X11/xorg.conf`

> Section "InputDevice" 

>    Identifier   "Generic Keyboard" 

>    Driver      "kbd" 

>    Option      "XkbRules"   "xorg" 

>    Option      "XkbModel"   "pc105" 

>    Option      "XkbLayout"   "tr" 

>    Option       "XkbVariant"     "f" 

> EndSection
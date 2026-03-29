The objective of this page is to give details about running Steam and a Windows application (in my case, Rockstart Games Launcher) on top of Linux Fedora (it could also be another distribution but steps may be slighlty differents) without needing Windows Operating System.

This is an aggregate of information of what I know and what I have found to get those little issues fixed.

# 1/ Install Fedora
I won't details this part as it is straight forward and well explained in Fedora documentation.

I have installed **Fedora KDE Plasma 43**.

# 2/ Install Steam
Source: [https://docs.fedoraproject.org/en-US/gaming/proton/]

I chose the terminal steps (Go to **Application Launcher > Konsole**):
```
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm -y
sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1
sudo dnf install steam -y
```

If Steam is starting but not opening, it is most likely it is the same error as mine (steamwebhelper is crashing - you can see details running journal -f from Konsole and reopen Steam).

In this case, just start Steam from Konsole terminal:
```
steam
```
This time it should open. 

From there, go to **Setting > Interface and disable "Enable GPU accelerated rendering in web views (requires restart)"**.
<img width="1388" height="1144" alt="Steam-Disable" src="https://github.com/charlesbenon/Linux/blob/main/Gaming/Pictures/Steam-Disable-GPU-Accelerated.png" />

After that, your steam client interface should work and you can install your games the same way as it is on Windows.

# 3/ Third Party application
Some of the games are not from Steam, but no worries, you can still ink them back to Steam.

For example, I have Red Dead Redemption 2 which is coming from Rockstart Games Launcher only providing a Windows .exe file.

In this case, you need to use Wine which will provide a compatibility layer between your windows Application and your Linux Operating System.

First step it to install Wine and Wineglass (providing a GUI) from the Software Centre.
<img width="1532" height="556" alt="Linux-Wine" src="https://github.com/charlesbenon/Linux/blob/main/Gaming/Pictures/Wineglass.png" />

After that, open Wineglass:
* Create a new prefix (Name is not important)
* When it is created, click on the arrow to Run .exe file
* Search for your .exec file (mine is Rockstar-Games-Launcher.exe)
* This will trigger the client installation

<img width="2048" height="767" alt="Linux-Wineglass" src="https://github.com/charlesbenon/Linux/blob/main/Gaming/Pictures/Wine-Rockstar.png" />

Final step, from Steam client, go to **Library > Add a Game** and look for the Rockstar Games Launcher.
From there, you can play to this new game.

# 4/ Steam Controller Issue

Since I got a new keyboard (Kinesis Freestyle 2), it was recognized as Controller from Steam (can be checked from Steam > Settings > Controller).
<img width="1353" height="1147" alt="steam-controller" src="https://github.com/charlesbenon/Linux/blob/main/Gaming/Pictures/Steam-Controller.png" />

This was only giving me problems with Fallout 4 (keyboard would just not respond, so, kind of annoying to play).
After checking multiple forums of people having similar issues for years (all ending to https://github.com/denilsonsa/udev-joystick-blacklist), that is the configuration I got working:

Check the devices by ID:
```
charles@fedora:/etc/udev/rules.d$ ls -l /dev/input/by-id/
total 0
lrwxrwxrwx. 1 root root  9 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-event-joystick -> ../event6
lrwxrwxrwx. 1 root root  9 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-event-kbd -> ../event4
lrwxrwxrwx. 1 root root  9 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-event-mouse -> ../event5
lrwxrwxrwx. 1 root root 13 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-hidraw -> ../../hidraw1
lrwxrwxrwx. 1 root root  6 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-joystick -> ../js0
lrwxrwxrwx. 1 root root  9 Mar 22 16:22 usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-mouse -> ../mouse0
lrwxrwxrwx. 1 root root  9 Mar 22 14:44 usb-Kingsis_Peripherals_Evoluent_VerticalMouse_D-event-mouse -> ../event3
lrwxrwxrwx. 1 root root 13 Mar 22 14:44 usb-Kingsis_Peripherals_Evoluent_VerticalMouse_D-hidraw -> ../../hidraw2
lrwxrwxrwx. 1 root root  9 Mar 22 14:44 usb-Kingsis_Peripherals_Evoluent_VerticalMouse_D-mouse -> ../mouse1
lrwxrwxrwx. 1 root root 13 Mar 22 14:44 usb-MSI_MYSTIC_LIGHT_7E7025010901-hidraw -> ../../hidraw0
```

In my case, I had to block the 2 following:
* usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-event-mouse
* usb-Kinesis_Kinesis_Freestyle2_PC_-_KB800-event-joystick

Which can be done using those 2 udev rules (make sure you keep the number, for priority purpose as well as the .rules extension):
```
charles@fedora:/etc/udev/rules.d$ sudo vi /etc/udev/rules.d/51-these-are-not-joysticks.rules
SUBSYSTEM=="input", ATTRS{idVendor}=="29ea", ATTRS{idProduct}=="800a", KERNEL=="event5", RUN+="/bin/rm %E{DEVNAME}", ENV{ID_INPUT_JOYSTICK}=""
SUBSYSTEM=="input", ATTRS{idVendor}=="29ea", ATTRS{idProduct}=="800a", KERNEL=="event6", RUN+="/bin/rm %E{DEVNAME}", ENV{ID_INPUT_JOYSTICK}=""
```

Reload the udev rules:
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```

From there that should work, try to close Steam and eventually unplug and plug again the keyboard.

In case, I would also try a reboot to make sure it still behaves the same:
```
reboot
```

# 5/ First Boot Keyboard Issue

Another issue I was having was a wrong login keyboard when opening the session for the first time (it would not happen after going to sleep for example).
This apparently happens because the system-wide layout settings differed from the user session settings.

So, to solve it, go to Simple Desktop Display Manager configuration file and add your keyboard layout:
```
/etc/sddm.conf
...
[Keyboard]
KeyboardLayout=us
```

After rebooting the computer, it should now work as expected.
```
reboot
```

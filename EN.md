Translate Yandex

Click on the item to get a detailed description below.

<details>
<summary>Installation and launch</summary>

1. Download and install [Autohotkey.com ](https://www.autohotkey.com/download/ahk-install.exe )

"Custom installation" => "Unicode 64" => All checkboxes => "Install"
![hippo](https://media.giphy.com/media/LerrohpjasApOHH9G1/giphy.gif)

2. Download the repository (Code > [Download Zip 👌 ](https://github.com/Kramar1337/Tower-of-Fantasy-AHK-flex/archive/main.zip ))

3. Configure "TOFu\data\tofuConfig.ini" as needed

3. Run "TOFu.ahk"
</details>

<details>
<summary>Service keys</summary>
You can re-bind to "data\tofuConfig.ini"

- End - Shut down AHK
- PgDn - Suspend - Resume AHK

</details>

<details>
<summary>Tray menu</summary>

- Reload - Reloads the script
- Pause-Play - Pause - Resume AHK
- forceUpdate - Download the script and import the settings (in fact - update)
- Reconnect client - Disable the Internet for the game for 1 sec. You need to configure the parameter "GameDirFirewall="
- Game settings - Additional settings: Freeze settings, Switch the game to [Directx 12 \ Directx 11](https://www.reddit.com/r/TowerofFantasy/comments/z6h5vp/guide_to_enabling_dx12_and_raytracing /)
- Create AHK shortcut - Create a shortcut on the desktop
- Exit - Shut down AHK
</details>

<details>
<summary>Functionality</summary>

__F1 - *Map__

The first click opens the map, the game is minimized

Pressing again - the game is minimized, the map opens

By pressing the hotkey, the script expands the window with the map and minimizes the window with the game if there is no map, the script will launch the map from the default browser

The configuration file has additional parameters "data\tofuConfig.ini", map selection, browser selection, mouse centering.

In the configuration file "data\GroupNameMap1337.txt " a list of names with the name of the map, the script focuses on a window with a matching name.

__F2 - *Overlay__

The first click - the pseudo overlay unfolds

Pressing again - the overlay collapses

- Left Right - switch pages
- ESC - collapses the overlay

__F3 - *Auto walking__

Sticking of the "W" button, the character flies-swims-runs by himself

If there is a parameter "UseControlSendVar=1", then the character runs even if the window is minimized (minimize the game window, press "F3" - the character ran)

__F - Fast Loot__

We clamp the "F" button: the script spams the "F" button

__F4 - *Slot for specific macros__

There will be rare, useless, specific macros lying here. Some macros may work with an inactive window. I went into the game, pressed "F4", cut the FPS (for example, RTSS, 10FPS norms) and went to play another game. I do not recommend going to games with a good anti-cheat.
Items marked "CS" can work even if the game is not in the foreground.

Open "data\tofuConfig.ini" configure the default macro by default "OldMacroBackVar=1"

Special macros can be switched "Alt + Up" and "Alt + Down" (arrows on the keyboard)

- 0 - Disable
- 1 - *CS AFK farming, spam "F" every 5 sec
- 2 - *CS AFK surfer's achievement, sticking of the "W" and "A" buttons
- 3 - *CS AFK farming on Hilda, spam "Click" every 3 sec (Honey Farm? Mounts?)
- 4 - *CS AFK farming, spam "F" sticking buttons "W" and "A". Garnet Farm(-75, -845)
- 5 - *CS AFK farming, spam "F" walking in circles "W" and "S", 5 seconds forward, 5 seconds back
- 6 - *SI AFK farming, outdated function, I do not recommend using.
- 7 - *SI AFK farming, Farm Frontier (Friendship, experience, materials. To work, press "F4" and select a slot. The script itself will submit a search and so on. Asist+, Autoboy+, Reconnect+. Auto mode and manual mode "FrontierTextSearch=1")
- 8 - *SI AFK farming, Farm tickets in the amusement park. We get on the horse and press "F4"
- 9 - *SI AFK farming, PVP. Open the PVP menu, press "F4" and the script plays PVP. Defeats bots, loses to players.
- 10 - *CS AFK Farming, AFK Ene Hold. He stands still and strikes with a hammer
- 11 - The distance of the camera. Always move the camera away
- 12 - *CS AFK farming, achievement climber. The elevator does not allow you to use the achivka? Stand against the wall and the script itself will crawl along the wall and cancel. Don't forget to enable automatic climbing in the settings.
- 13 - *SI AFK farming, Fishing. Turn on the script and start fishing, the script will catch the fish itself and continue fishing by itself.

*Farm stuff works well on the "VMware workstation" virtual machine, possibly on "VirtualBox" (° ʖ °)

__F6 F7 F8 - Switch preset matrices__

Playing with different builds, we switch between sets of armor, weapons, matrices. The game provides the ability to create armor and weapon presets, but there are no matrix presets. The script switches the presets of the matrices. It is necessary to bind the schedule in "data\tofuConfig.ini".

Settings:

Parameter "Set1Name=ElectroDD" set the name

Parameter "Set1ArraySlot1=3-2-2-3" [Number in order](https://i.imgur.com/T2Lz9bW .jpg) in the matrix selection menu

Parameter "key_Set1matx=F6" hotkey

Parameter "Checkbox1Set1matx=1" enable disable hotkey

How to use:

Open the weapons tab and press "F6", the script will mix the matrices and set them according to the config settings.

Possible problems:

The script is too slow-does it interfere with the matrix too fast? The parameter "SetSleepMtx=250" is responsible for the delay of clicks, the interface lags on DX11 and at high speed the script will go wrong. By the DX12 output, I think you can reduce the delay.

As the game progresses, new matrices will drop out and the schedule will change.

The flow is interrupted by pressing any key.

__F9 - Automatically accept the lobby__

When the online subsides, the selection of players in the dungeon will take a long time, the script will look for an orange stripe and accept the game.

The first click is to launch the assepter

Pressing again - the script will stop

__Z - Skip dialogs__

There are 2 modes available in "data\tofuConfig.ini":

- ModeSkipNPS=0 manually hold "Z" and wait for the end of the dialogs
- ModeSkipNPS=1 the first press starts the auto-skip, the second press cancels it

Mode "0" response delay 180ms, less likely to conflict with chat

The "1" mode prevents you from writing to the chat, but it skips dialogs more effectively (rerollers will be happy)

PgDn - Suspend - resume AHK, will help solve the problem with the chat

__X - Endless Climbing__

The name speaks for itself. The main feature of the script, the basis of the basics!, perfectly measured the timings, after using the script, it will not be possible to play without the script. It does not work as effectively on inclined surfaces.

__4 - Abuzny flight__

A legal fly hack? They will allow you to hang in the air and slowly fall. There is something better, more on that later. Open "data\tofuConfig.ini" bindim "key_flyhackGajetKey=vk52"

How to bind? In the game, we put the glider gadget in a slot convenient for us, open "data\debug\ VirtualCodeKeys.ahk", click on the button that uses the glider and get a virtual code, click "Copy" and paste the parameter "key_flyhackGajetKey= virtual key number" into "data\tofuConfig.ini"

Or find a virtual code here - [Virtual Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes )

In the game, just hold down the "4" button and we hang in the air (slowly falling)

__V - Macro Key__

By pressing the "Macro Key", the selected macro is launched below:

- Numpad 0 - Off
- Numpad 1 - AutoAttack(70ms) - Just spamming a mouse click (it can't be faster, it kicks from the server when the server freezes)
- Numpad 2 - InventoryClicker(15ms) - Spamming a mouse click faster.
- Numpad 3 - AutoFlyHack (Equip and bind the glider), first click "Macro Key" - on, second click "Macro Key" - off

You can fly the entire map along and across on one strip of stamina: climb higher, jump and press "Macro Key"

- Numpad 4 - TianDash
- Numpad 5 - RubyAA
- Numpad 6 - FRIGG Shift+LButton
- Numpad 7 - Bhop 50ms (Jetboard Jumping) (Ride a surfboard on the ground)
- Numpad 8 - Samir Dash walking jerkily [Youtube](https://www.youtube.com/watch?v=5pifo1iYAG8 )
- Numpad 9 - Nemesis Air hold (While in the air to hold the "Macro Key")
- NumpadAdd - Diluc Vertical Flight (Equip and bind the glider) [Youtube](https://www.youtube.com/watch?v=5pifo1iYAG8 )
- NumpadSub - Click Hold, hold the mouse click (If "UseControlSendVar=1" the window shot through 500 ms)
- Alt + Numpad 0 - Lin hold [Youtube](https://www.youtube.com/watch?v=SiNaSr4MjXo )
- Alt + Numpad 1 - Samir (high jump and spam attacks)
- Alt + Numpad 2 - Lyra God Mod + Car factory?
- Alt + Numpad 3 - Nemesis
2NH - Alt + Numpad 4 - TSUBASA R5 [Top DPS](https://docs.google.com/spreadsheets/d/1ZrJokNh_0AF_9welc7Etz6K8jlpzi5bXpiWz-mQZa78/edit#gid=0 )
- Alt + Numpad 5 - SHIRO Annihilation (Settings => Basic => Hit Frame - OFF)
- Alt + Numpad 6 - Claudia long jump [Youtube](https://youtu.be/5pifo1iYAG8?t=171 ), configure "ClaudiaJumpVar=0"
- Alt + Numpad 7 - Qiqi Vertical Flight (Equip and bind jetpack). Flight to Coco Riter.
- Alt + Numpad 8 - SHIRO Chakram (Settings => Basic => Hit Frame - OFF)
- Alt + Numpad 9 - Alyss long jump (Flies worse than Claudia), configure "AlyssJumpVar=0"

Different PCs with different ping and different FPS need different latency. The default delay is "315", for the settings, open "tofuConfig.ini", set "ClaudiaJumpVar=0" and calibrate the value with the up-down arrows in the game, write the ideal value to "tofuConfig.ini"

Open "data\tofuConfig.ini" bind "key_flyhackGajetKey=vk52"

[Virtual Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes ) for "data\tofuConfig.ini"

__N - Claudia long jump__

Everything is the same only with a separate button

The bind of the button "key_ClaudiaLongJumpOth=N", Enabling disabling "Checkbox1ClaudiaLongJumpOth=0"

</details>


<details>
<summary>Configuration file</summary>
There is a file "data\tofuConfig.ini" in the folder, you can configure all the buttons and disable the functionality you do not need

[Virtual Codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes )
</details>


<details>
<summary>Security</summary>

It is difficult to briefly explain how AutoHotkey and anti-cheats work, everything will be in detail later.

Crutches that don't help much. There are 4 items in the configuration file "data\tofuConfig.ini" 

 - ScWinrenamer=1 Window Renamer
 - ScRenamer=0 Script Renamer
 - ScHachCh=0 Hash changer
 - ScRandomTime=0 Randomizer

In theory I would be in an executable file "AutoHotkeyU64.exe " I cleaned up mentions of AHK through "Resource_hacker": Name, description, icon, etc. 

Then run the modified file through "VMProtect". 

Then rename the executable file to "SmackMyAss.exe " and change the extension "TOFu.ahk" to "TOFu.1337Flex" open with "SmackMyAss.exe "  

Set "ScWinrenamer" "ScRenamer" "schachch" "ScRandomTime" to "1", rejecting "UseControlSendVar" to "0"

Interpreter + script on a flash drive, run before the game and extract

Chance of being caught 0.0000000001%

Something else...
</details>

<details>
<summary>Problems</summary>
The script does not run \ Runs but nothing works at all?

 - The main reason I use "AutoHotkeyU64.exe " 64-bit Unicode version with Cyrillic support. You have a different version. You need to remove AutoHotkey and install it following the instructions. "Custom installation" => "Unicode 64" => All checkboxes => "Install"
 - Something is interfering with the correct operation of the script. Add to the antivirus exception.

Some function does not work correctly, does not work at all.

 - After the update, the variables were clogged, delete and download again.

 - Probably a test function, you need to report the problem by opening a ticket on Github and describing in detail what and how.
</details>


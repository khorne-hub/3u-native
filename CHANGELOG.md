# Changelog

[Español más abajo](#español)

## 1.2.1

Install over 1.2, or let the app do it: from 1.2 the official app and the official PC version update themselves
(gear, **System**, **Check now**). **No need to build the game code again:** the code library is the same as
1.0.2.6's to 1.2's. From 1.1 or older, install it by hand as always.

From the app: if Play Protect asks, tap **More details**, then **Install without scanning** (or **Install
anyway**, depending on the phone), or **Scan app** if you prefer; if it stopped the install, **Try again** on the
app's screen asks again without downloading anything.

### New

- **Item wheel:** choose where it opens and how big it is. In **Customize controls and HUD**, drag the ring's preview
  wherever you want it and resize it (50–120 %), or set **Wheel size** and its horizontal and vertical position in
  **Controls** › **Buttons on the screen** (handy with a controller or keyboard). **Reset** puts it back in the middle
  at 100 %. Its button still moves and resizes like any other control. Until you move it, the button now sits by the
  item bar, always whole on the screen.

### Fixed

- **Single-screen mode, the town's large screen:** when it gave the buttons back to the game for a menu of the game's
  own, the screen could blink: for a moment neither screen was shown. Now the touch screen comes over the main one at
  once, whole (the same change as MHXX's, its World Map).

## 1.2

Install over 1.1. **No need to build the game code again.**

1.2 brings the item wheel, the update from inside the app, khorne-ports for your saves, the public rooms' search and the
fixes for what you reported in #mh-bug-reports after 1.1. The code library is the same as 1.0.2.6's to 1.1's. On a
phone, install it over the app you have: your save, your settings, your control profiles and your library stay as they
are. On PC, unzip `MH3U-PC-1.2.zip` over your MH3U folder: the game code you built still works, and your save stays in
`%APPDATA%\MH3U`. This one still goes in by hand; from 1.2 on, the official app and the official PC version can update
themselves.


### New: controls

- **Item wheel** (gear, **Controls**, **Buttons on the screen**, **Item wheel**, off as it comes): the pouch as a ring
  of 8 slots, each item always in the same direction, with the game's own icons, names and counts. Open it with its
  button (held and slid to an item, or tapped and an item tapped), a long press on the item bar, a key on PC (G, with
  the mouse) or a controller button you choose (with the right stick). **Use the item picked on the wheel** (off as it
  comes) uses it at once.
- **Control profiles from another port** (gear, **Controls**, **Control profiles**, a profile, **Import from another
  game**): a profile of the MHGU, MHXX or MH4U port found on this device (`Documents/<game>/profiles`, the khorne-ports
  folder, or a .zip their **Export** made) comes into this one; the controls this game hasn't are listed. Each port
  keeps a copy of its profiles in `Documents/<game>/profiles` for the others.
- **The locked run goes on** after a menu you open and close (touch controls): the stick's sprint lock and the auto-run
  button take the run up again as the menu closes. While the menu is open, the stick moves its cursor.

### New: the update, your saves, online

- **Update from the app** (only the official app, Android and PC): when a new version is out, the app shows it at the
  start with its size and **See changes**; **Update** downloads it from this project's Releases, checks its SHA-256 and
  that it is signed with the official key, copies your save to the backups and installs it (gear, **System**, **Check
  now** looks at once). Android asks you to confirm, and the first time to let the app install apps. If Play Protect
  asks, tap **More details**, then **Install without scanning** (or **Install anyway**, depending on the phone), or
  **Scan app** if you prefer; if it stopped the install, **Try again** on the app's screen asks again without
  downloading anything. On PC (**F1**, **System**, **Check now**) the zip is checked, the game closes,
  `MH3U-updater.exe` puts the new files in (never your saves, settings, mods or game code; if anything fails, everything
  is put back) and the game opens again. A copy signed with another key keeps the notice that opens the release page.
- **khorne-ports** (gear, **System**, **Your game**, **Save folder**, **Use khorne-ports (sync)**; Android and PC): one
  folder for the saves of every port, `khorne-ports/MH3U`, for a sync app to carry between your PCs and phones. Your
  save is copied and checked first, with a backup. If the folder already has another save, both are shown and you
  choose. When another port already uses khorne-ports, the start offers it. **Sync between devices** explains the rest.
- **Public rooms** (gear, **Multiplayer**): every room of this game, not only 40, with **Search** (part of a room's name
  or of its host's), **Show** (with a free place, without a password) and pages of 10. Only MH3U's rooms are listed.
- **Heat limit: No limit** (gear, **Graphics & Audio**, and the builder's screen), besides Normal and High (fan), with
  its warning in red: the device can get very hot and use much more battery. At your own risk.

### Fixed

- **A combined A+X+R button while running** did X and A first and R a moment later: now all three together, as with R
  held.
- **The game closed at every start after a cheat was turned on** (one made for another version of the game): the error
  screen says a cheat was on and offers **Turn off the cheats and open again**.
- **Garbled textures after a quest** (colour noise on the ground, a magenta sky), as seen in the MHXX port, whose
  drawing code this port shares: a picture the game drew at the quest's end could be written back over textures loaded
  in the same place. To be confirmed by the players.
- **Confirm and Back plates:** a quick tap is no longer lost. In single-screen mode they also show where the touch
  screen comes over the game for a menu (character select, the title), and at the quest counter's card, never over the
  talk box.
- **Chat lines in Japanese** (an MHXX player's) showed boxes: their kana now as romaji (the app's fonts have no Japanese).

## 1.1

Install over 1.0.2.7. **No need to build the game code again.**

1.1 brings the suggestions chosen from #mh-suggestions and the fixes for what you reported in #mh-bug-reports after
1.0.2.7. The code library is the same as 1.0.2.6's and 1.0.2.7's. On a phone, install it over the app you have: your
save, your settings, your control profiles and your library stay as they are. On PC, unzip `MH3U-PC-1.1.zip` over your
MH3U folder: the game code you built still works, and your save stays in `%APPDATA%\MH3U`.

### New: controls

- **A picture on every button:** the menu pad's tabs (L and R) and SELECT take a picture too, and the editor moves and
  sizes the tabs and SELECT one by one.
- **Picture sets, by name and by weapon:** a picture named after a button goes on that button by itself when you add it:
  `<button>.png`, such as `attack.png`, `dodge.png`, `guard.png`, `sheathe.png`, `stick.png`, `stick_knob.png`,
  `menupad.png`, `ml.png` or `combo1.png` (the editor's **Picture** window shows each button's name). With a weapon in
  front, `<weapon>-<button>.png`, it shows only with that weapon in hand: `gs`, `ls`, `sns`, `db`, `hammer`, `hh`,
  `lance`, `gl`, `sa`, `lbg`, `hbg`, `bow` (for example `gs-attack.png`, `bow-fire.png`). On Android the
  pictures screen adds a whole folder at once; on PC you pick several files. The names are the same in the MHGU, MHXX,
  MH3U and MH3U ports, so a set can be shared; export a profile to share it with its pictures.
- **Letters over a picture:** each button's **Letters** (in the **Picture** window) draws its letters, such as "A+X",
  over your picture.
- **Named control profiles:** a profile's page has **Name**, and the name shows in the lists (Bow, Lance, Emulator...).
- **Auto-run button** (gear, **Controls**, **Buttons on the screen**, off as it comes): a tap starts a run that keeps
  going by itself; another tap, the stick, the weapon or a menu ends it.
- **ZR opens the chat in towns:** the touch ZR in a town opens the chat with the keyboard up, to write a line at once.
  In a quest it works as before.
- **The menu pad at the controls' opacity:** in single-screen mode the menu pad and its tabs were drawn a third as
  strong over the game's menus, hard to see.
- **Confirm and Back in menus** (gear, **Controls**, **Buttons on the screen**, on as it comes): with a menu of the
  game's open and the touch screen hidden, two plates, **Back (B)** and **Confirm (A)**. They don't show where the
  screen already has those buttons. In single-screen mode they show too (START, the lists), beside the help line.

### New: graphics

- **SGSR 1** in the **Upscale filter** (gear, **Graphics & Audio**): Snapdragon Game Super Resolution 1 scales the top
  screen up in a single pass, lighter than FSR 1, on any GPU. **SGSR 1 sharpness** sets how sharp its edges are (80 %
  as it comes). On a phone the filter also has **Sharp pixels**, as on PC.
- **3D resolution above the screen's:** 125, 150 and 200 % (supersampling), shown in red with a note: more GPU and
  memory; it can lower the FPS, heat the phone or close the game, at your own risk.
- **Vignette** (gear, **Graphics & Audio**, **Colour**, off as it comes): the top screen's corners darker, 0 to 100.
  Never over the touch screen or the app's menu.
- **Heat limit** (Android; gear, **Graphics & Audio**, and on the builder's screen, the same setting): **Normal**, as it
  comes, for phones, or **High (fan)**, with a warning, only for devices with a fan such as gaming handhelds. With High
  the game keeps its threads off the power-saving cores and raises the clocks sooner, and the phone build goes one heat
  step further and pauses with the battery at 52 °C instead of 47 °C. On a phone without a fan it can get too hot and
  drain the battery faster.
- **FPS counter size:** Small, Medium (as it comes) or Large, as in the MHGU port.

### New: hunting aids, online, your files

- **Weapon tree: show what's ahead** (gear, **Graphics & Audio**, **Screen and HUD**, **Hunting aids**, off as it
  comes): the weapon tree names every upgrade of the line, with its stats and materials, instead of a "?" after the
  next step.
- **Invite from the chat:** the chat's options (its gear) have **Invite to this room**, and your friends join with one
  tap. **Join this room** shows only on lines of this game, and the chat names the games the same way in the four ports.
- **A question about mods before going online** (gear, **Multiplayer**, **Warn about mods**, on as it comes): once a
  session, before you join or host a room or a hub, it names the mods and cheats you have on (the other hunters see
  what they change): **Turn off the cheats and go on**, **Go on with them** or **Cancel**. It never stops you from
  playing online.
- **The chat window** is sized from either bottom corner, each one a thumb's size.
- **Your save backed up** (Android): at the first start after an install or an update, and once a day while your save
  is in the app's own folder (an uninstall deletes that one), a copy of it goes to `Documents/MH3U/backups` (without
  access to that folder, to the app's `save_backups`). The last 5 of each kind are kept.
- **Visible folder** (Android; on the builder's screen): `Documents/MH3U`, or a folder you choose, keeps the builder's
  downloads (`tools`: Python and Zig are not downloaded again after **Delete the tools**, a reinstall, or on another
  phone with a copy of the folder), copies of the logs (`logs`) and your save's backups (`backups`). Android/data can't
  be opened on most phones; this folder opens with any file manager. It needs access to all files (Android 11 and
  newer) or the storage permission (Android 10 and older); without it everything stays in the app's folder, as before.

### Fixed

- **The phone's keyboard closed the game on Android 10 and 11** (the chat, a local hub's name, the character's name):
  the first key called something Android only has from 12 on. To be confirmed on those phones.
- **Map a controller:** while it was being mapped, the controller's A worked as Back and its B chose Skip. The menu no
  longer reads the controller you are mapping.
- **30 FPS felt choppy on Android 12 and newer:** the app asked the screen for 30 Hz, and some phones then went between
  30 and 60 Hz now and then. It never asks for less than 60 Hz now, as the display mode the app picks.
- **Adreno 610 slower since 1.0.2.7 (30 → 20 FPS):** the Adreno fix's 3x floor applies only with its V@05xx drivers,
  where the GPU got lost; with a newer driver (V@0615) the 3D resolution is the one you choose. The log says the driver.
- **Single-screen mode, the touch screen over the game in a notice** (a full pouch, issue #14): after 1.0.2.7 it no
  longer flickered, but it stayed over the game. A menu of the game's that comes and goes is now a notice, and the touch
  screen is not brought over the game for it; a menu that stays for a second is shown.
- **A wide screen (20:9), START > Info > Equipment in a quest:** the weapon's icon, its sharpness bar and the slots went to
  the left edge, over the labels. They are in their panel now; the HUD stays at the edges.
- **Online, Sync small monsters:** each small monster gets its own state back in the very frame your area changes (the
  check ran every 33 ms, and MH3U lets the old area's small monsters go 2 to 4 frames after the change, so it could come
  too late). To be confirmed by the players who saw the crash online.
- **The builder's screen and the notices:** a button's label is no longer cut off; the button grows with it.

## 1.0.2.7

1.0.2.7 fixes what you reported in #mh-bug-reports after 1.0.2.6. **No need to build the game code again:** the code
library is the same as 1.0.2.6's. On a phone, install it over the app you have: your save, your settings, your control
profiles and your library stay as they are. On PC, unzip `MH3U-PC-1.0.2.7.zip` over your MH3U folder: the game code you
built for 1.0.2.6 still works, and your save stays in `%APPDATA%\MH3U`.


### Fixed

- **Online, a crash when changing areas with Sync small monsters on:** the sync left its marks on the small monsters of
  the area you were leaving, and the game could close while it unloaded them. Now only the small monsters of your own
  area are synced, only while another hunter is there, and each one gets its own state back as soon as you leave.
  Sync small monsters stays on as it comes.
- **Single-screen mode with the touch screen hidden felt choppy:** in a quest the app sometimes took a picture of the top
  screen for one of the hidden touch screen's and left it out, so about 1 frame in 4 repeated the one before. Those
  pictures are drawn now: at 30 FPS the long stutters (over 50 ms) are 2 to 4 times fewer, as smooth as with the touch
  screen shown.
- **The FPS counter tells the pictures you see:** when fewer of them reach the screen than the game makes, it shows both,
  for example "30 FPS (21 shown)".
- **Adreno 618 and Adreno 610 on their system driver (Vulkan 1.1):** the 618 drew coloured bars and blocks over the 3D
  picture at a low 3D resolution (#112), and the 610s closed with a lost GPU, nearly always at 1x or 2x. Both now get
  the Adreno fix's 3x floor, as the 619 does. It costs some speed on the 610: if your phone shows no bars and doesn't
  close, you can turn it off (gear, **Graphics & Audio**, **Advanced**, **Adreno fix**: Off). A driver of your own
  (Turnip) isn't affected.
- **PowerVR GM9446, a black screen with sound:** its shared picture buffers came back empty, so the screens now reach
  the display as pixels read back. To be confirmed by players with that GPU.
- **Huawei Maleoon 910, a crash while building graphics:** its compiler closed the game with several graphics built at
  once; they are built one at a time now, as on PowerVR.
- **A menu that flickered or showed an old picture:** a menu that changes only a few bytes of what it draws (the weapon
  stats, for one) could slip past the check that tells changed graphics apart. Small pieces are now compared whole.
- **Hubs over mobile data:** the hub server's name is looked up with a time limit (the last address that worked is used
  if the lookup doesn't answer), every address is tried, a failed try comes again after 5, 10 and 20 seconds and then
  every 30, and the log says why it failed.
- **Build on this phone and the heat:** a hot phone now builds slower (fewer workers at once) instead of pausing for good.
  It only pauses with the battery at 47 °C, for up to 5 minutes, and **Go on anyway** goes on at once. If Android stops
  the app during the build, the build starts again by itself (up to 3 times), and when you open the app again.
- **What you type stays out of the log:** while you type, the log no longer records the keys, and never letters, numbers
  or symbols.
- **System bars hidden again after a notification,** on phones where they stayed on screen: when the game gets the focus
  back, or within 3 seconds (not in a window or in split screen).
- **Controllers:** one that calls itself "Consumer Control" but has sticks and ABXY counts as a controller, and a
  controller in keyboard mode is told with a notice.
- **A controller removed while playing no longer closes the game.**
- **Touch, a slide from R:** a slide from R onto another button presses it at once (it waited 300 ms first).
- **Single-screen mode, a touch screen that blinked:** a game menu that comes and goes quickly no longer makes the touch
  screen blink in and out.
- **Touch, the item bar's arrows** each bring the item on their own side (they were swapped).
- **Touch, R while running:** a control that presses R while the stick's run holds it reaches the game as a new press.
- **Move the HUD:** the monster health bars are dragged from where they are drawn.
- **Game files:** an encrypted or cut-short copy of the game is told before a build, with what to do, and a library made
  for another game, version or update says so.
- **PC:** on Proton or Wine (Steam Deck, Linux) the game code builder runs from a folder of its own and says clearly when
  it can't run; where the system has no vertical-blank wait, the pacing follows the monitor's refresh rate; and a window
  that stays black for a minute switches to showing the picture another way.
- **Tavern, a crash on entering:** a save whose body type was out of the game's range closed the game there; now it is
  read right and you get in.
- **Frame generation, a smear beside a moving hunter:** where the hunter or a monster moves one way and the ground
  another, each pixel of the made picture now takes the motion that fits it, so the ground no longer drags along with
  them. On the same pictures, about a fifth fewer badly made spots.
- **Adreno 650 and others on a Vulkan 1.1 system driver, rectangles in the bloom:** every pass now covers its whole
  picture. To be confirmed by players with that GPU.
- **Back on the system's GPU driver after one of your own,** the error screen came until
  `user/cache/pipelines/driver-*.bin` was deleted by hand: the pipelines the driver saves are now kept for the driver
  that made them, and another driver's file is deleted by itself. The first start after this update makes them again
  once.
- **Game files screen after an update:** the line about a code library of another version now says why (each version
  brings its own game code) and points to **Build on this phone**.
- **Logs:** fewer repeated lines (the local network's "Not connected yet" a few times, the missing addresses on one line), and a minute with no picture while the game is busy says where the game was.

## 1.0.2.6

**Build your code library again.** Unlike 1.0.2.5, this version needs a new one: small monsters are now synced online
and Moga quests come to Port Tanzia (below), and that changes the game code. The first time you open 1.0.2.6, the app
says your library is from another version: tap **Build on this phone**. On PC, `MH3U.exe` says the same: press **Build
the game code on this PC**, then **Build** (the tools are already there if you built it on this PC before). Your save,
settings and control profiles stay as they are.

1.0.2.6 brings MHGU for Android's online options to Port Tanzia, a comfort of the MHXX port, fewer graphics built again,
Mipmaps and less work for the renderer.

### Online, as in MHGU for Android (gear, **Multiplayer**)

- **Monster health** (a new page): the large monsters' health in Port Tanzia's quests by the number of hunters on the
  quest, one value each for 1, 2, 3 and 4 hunters (x1.00 is the game's, as it comes). It applies from the next quest. In
  someone else's port its host's values are used, so everyone fights the same monster (between players of this app;
  players on Azahar see the game's health). Moga's quests played in Moga stay as the game has them.
- **Moga quests in Port Tanzia** (on as it comes): L or R on a level's quest list at the port's counter shows that level's
  Moga village quests your save has unlocked (with the game's names and cleared marks), to play them with others; L or R
  again, the port's. Whoever joins one needs nothing more. Their large monsters' health: **Moga quests in the port** (x2.00
  as it comes, on the **Monster health** page), then the hunters' value.
- **Sync small monsters** (on as it comes): in a quest with others, the first hunter in an area runs its small monsters
  and the others see the same ones in the same places. Before, each phone ran its own, so they were somewhere else on
  each. Everyone needs it on; off, each one runs its own again.

The Moga quests in the port and the small monsters are why the code library is new.

### From the MHXX port

- **Eat and drink faster** (gear, **Gameplay**, **Comforts**; off as it comes): potions, drinks and meat as fast as with the
  Speed Eating skill, without having it; **Faster still** makes them even quicker. You still can't walk while drinking.
  It takes the place of the two eating cheats earlier versions added to your cheats: they are taken out, and if one of
  them was on, the comfort comes on the same way. (MHXX's Grass and Skip scenes with A have nothing to do in MH3U: no map
  of it has a grass field, and its scenes are videos and camera scenes. They aren't shown.)

### Graphics

- **Fewer graphics built again:** the game loads its vertex programs over each other, so a program that came after a
  longer one looked new, and the graphics that use it were built again while the picture waited. Now a program is known
  by the part of it the game runs, and the picture is the same. The first start after the update builds the saved list
  of graphics again, once.
- **Mipmaps** (gear, **Graphics & Audio**; on as it comes): far textures are drawn from the smaller copies of them the
  game keeps, with the game's own filters and level of detail, as the console draws them: far ground, walls and grass no
  longer shimmer when the camera moves. Off: every texture at its full size, as before. It applies at once.
- **Less work for the renderer:** the part of the drawing that runs on the processor does the same work in less time
  (fewer checks and copies for each thing it draws), and before using an image the graphics card no longer waits for a
  stage of work the renderer never gives it. The picture is the same. On a weak phone (Moto g06) MH3U shows about 12 %
  more frames; on a phone that already reaches its screen's rate, nothing changes.

### Fixed

- **End the wait, online, now waits for everyone:** after a quest with others, holding ZL+ZR (gear, **Gameplay**, **End the
  wait (held)**) ended the wait only for whoever held it: that player went on to the rewards while the others still
  stood in the map, waiting. Now the wait ends once every player of this app in the quest has held the buttons, as the
  option's help says and as in MHGU for Android. Alone, it still ends at once.
- **Hubs on the default server:** the default hub server is now `meoli.viewdns.net`, run by Klark231, a player of the
  community (not by this project), and it hosts MH3U's hubs. The one before, run by MHGU's players, only lists MHGU's
  hubs: it answered that the app speaks another version and the app said it "did not answer", so MH3U's hubs never
  worked there. If you kept the default, the app moves to the new one by itself; a server you typed stays as it is. A
  server that doesn't host this game's hubs now says so (in **Check hub server**, when creating a hub and when joining
  one) instead of "did not answer".
- **PC, a folder with letters outside English:** with `MH3U.exe` in a folder whose path has letters such as é, ñ,
  Cyrillic or Japanese, on a drive without short (8.3) file names (most drives other than C:), the game didn't read the
  options it keeps in `user\mh4u.ini` (the comforts, the hunting aids, multiplayer and the rest) and played with their
  defaults. It reads them now.

## 1.0.2.5

It installs over 1.0.2.1 and 1.0.2, and your code library stays valid: there's no need to build it again.

- **Less work for the phone in every frame:** the game's 3D models were copied again for the graphics card in every
  frame, although most of them don't change from one frame to the next. Now each one is copied once and used again
  until the game changes it, and the picture is exactly the same.
- **The monsters' health bars no longer go under the FPS counter:** on 20:9 phones the counter at the top lay over the
  bars. Where the two meet, the bars now go just under it; on narrower screens nothing changes.
- **Move the HUD for touch** (new, on by default: gear, **Controls**, **Touch controls**): with **HUD at the screen's
  edges**, the area map went to the right edge, under the buttons there. While the touch controls are on the screen of
  a 20:9 or 19.5:9 phone, the map now goes left of the buttons at the top right. It can still be moved in **Customize
  controls and HUD**. Off, or with a controller, the map is where it was.

## 1.0.2.1

It installs over 1.0.2, and your code library stays valid: there's no need to build it again.

- **Light and shadows on wide screens (20:9 and wider):** the sunlight and the shadows were missing on these screens (a
  darker picture, no shadows under hunters and monsters): the top picture was too tall for the game's own video memory.
  It is now drawn at most 520 rows tall and widened to your screen; at 19.5:9 and narrower nothing changes.
- **Low-end mode no longer darkens the game:** MH3U's bloom is part of its lighting, so Low-end mode leaves it on. If you
  had Low-end mode on, the bloom comes back on once, at the first start of 1.0.2.1.
- **The log no longer grows without limit:** two messages that filled it (thousands of lines a minute on some phones) are
  said a few times with their count, and a session's log stops at 16 MB.

## 1.0.2

The first version of MH3U for Android and PC: Monster Hunter 3 Ultimate, recompiled the way MH4U for Android and PC is,
with everything MH4U for Android and PC 1.0.2 has that exists in MH3U. It starts at 1.0.2 so the three ports (MHGU, MH4U
and MH3U) go together from now on.

The release has the APK, `MH3U-1.0.2.apk`, and the PC version, `MH3U-PC-1.0.2.zip`, each with its SHA-256. Neither
has anything of the game: the app and the program build the game's code from your own copy, once (on the phone about an
hour and a half on a low-end one; on a PC 10 to 40 minutes).

### What you need

- Your own copy of Monster Hunter 3 Ultimate for the USA (title 00040000000AE400), decrypted, as a `.3ds` or `.cci`. It
  has no update. The European copy isn't supported yet.
- Android 9 or newer, 64-bit, with Vulkan; or Windows 10 or 11, 64-bit, with a Vulkan graphics card.

### On Android

- **The game's code built on the phone,** with no PC, as MH4U's: **Cancel**, **Go on**, **Start over**.
- **The picture:** your phone's own resolution, widescreen from 4:3 to ultra-wide with the HUD at the edges, 15 to 240
  fps with the game at its own speed, **Steady frame rate**, **Low-end mode** with **Toaster** and **Brick**, frame
  generation, FSR 1, **Fast scaling (more FPS)**, the PS1 filter, **Colour** with three presets, switches for shadows,
  effects, each screen filter and reverb, the field of view, HD texture packs (KTX2 and half size too) and your own GPU
  driver.
- **Single-screen mode as MH4U's:** the game itself draws the touch screen's menus on the main screen, sharp and beside
  what they belong to (the main menu, the save's choice, character creation, START and its Item Pouch, the item boxes,
  the supply box, the shops with how many and the total, the Smithy and the Armory, the quest counters and the Tavern's
  Quest Board, the rewards, Cha-Cha and Kayamba, the farm), worked with the buttons, the menu pad or a slide; OK and Back
  are A and B; nothing covers a talk, a sign or the hunter. The touch screen's button brings it back with the menus on it.
- **The app in the colours of water:** the settings, the buttons, the editor and the app's screens in the sea green and
  gold of MH3U's icon.
- **Touch controls** made for MH3U: the controls follow the game (the hunt, the menus, the talks, bows and bowguns), the
  menu pad (also in the supply box, the rewards and "Save your progress?"), the item bar without the D-pad, lock on (also
  under water), the area map as one piece with the hunter's arrow and the monsters' icons, every part of the HUD moved,
  resized or hidden with its frame right on it at any screen shape, HUD size, 10 profiles (as `.zip` too), 15 combined
  buttons, Hold, your own pictures, gyro aim with a bowgun.
- **The camera up and down on land too:** a drag moves it smoothly through the game's six heights; under water it turns
  every way and swims you up and down.
- **The HUD at 4:3** and with any field of view, whole and in its place.
- **A keyboard and a mouse on the phone:** held keys walk and turn, a captured mouse turns the camera.
- **Smoother:** the game's own short stops every 15 seconds or so (its local session being rebuilt) are gone, and the
  renderer leaves out what a hidden touch screen would draw.
- **Hunting aids** (optional): damage numbers with **By hit**'s colours, the monsters' health bars with their names, the
  monsters on the map, the bow aimed at the monster.
- **Comforts** (optional): gather everything in one press or hold A, move to cancel the flex, B cancels the sharpening, the
  rewards with no time limit, ZL+ZR ends the wait, **Send all to the box**, faster eating and drinking cheats, and the
  Smithy's weapon tree with the game's icons, from the Forge and the Upgrade lists.
- **Saves** from Azahar, Citra, Checkpoint and JKSM, export, a save folder of your own with `save_backups`; event quests;
  mods with their load order and conflicts; cheats in Azahar's format.
- **Multiplayer** in Port Tanzia: hubs on the internet with no ports to open, rooms on your network and Azahar's, phones
  and PCs together, the chat, a whole quest together. MH3U's hubs and rooms are its own: they never mix with MH4U's. At
  the pier, if the host's A shows the other hunter's name, a step aside makes it **Depart on Quest**.
- Verify game files, the error screen with Share log, the game waits while the settings are open and while the app is out
  of sight, a home screen shortcut, update notices.

### On PC (MH3U for PC)

- `MH3U.exe`, MH4U for PC 1.0.2's program on MH3U's game: it builds the game code itself from your game, with keyboard and
  mouse (MH4U for PC's keys), any window, up to 240 fps or no limit, VSync, HDR, the touch screen beside the game or
  single-screen mode, F1 (the app's settings), F2 (your controls), Discord with the place, the quest, the monsters, your
  weapon and HR, controllers, and multiplayer with phones.

### Found and fixed while making it (also in MH4U's code, for its next version)

- The game kept running behind the home screen on some phones (Android 15): now it waits from the moment the app is out
  of sight.
- A host now drops a player who left a room without leaving the network (the app closed, a crash, the network gone).
- The rewards screen's background could show noise when the game's shaders were still being prepared.
- A host could close when a guest dropped out of a quest (the picture behind the supply box, written back late over
  memory the game had given to the hunters' armour): the late write-back now leaves alone what the game wrote after.
- After moving a piece in Customize controls and HUD, the game runs a moment more, so the piece is drawn where its frame
  is; a keyboard key held on a phone no longer lets go by itself, and a captured mouse turns the right way on Android 12
  and 13.

---

## Español

## 1.2.1

Se instala encima de la 1.2, o la instala la app: desde la 1.2 la app oficial y la versión de PC oficial se
actualizan solas (engranaje, **Sistema**, **Buscar ahora**). **No hace falta volver a crear el código del juego:** la
librería de código es la misma de la 1.0.2.6 a la 1.2. Desde la 1.1 o una anterior, se instala a mano como siempre.

Desde la app: si Play Protect pregunta, toca **Más detalles** y después **Instalar sin analizar** (o **Instalar
de todos modos**, según el teléfono), o **Analizar app** si lo prefieres; si frenó la instalación, **Reintentar** en
la pantalla de la app vuelve a preguntar sin descargar nada.

### Nuevo

- **Rueda de objetos:** elige dónde se abre y qué tamaño tiene. En **Personalizar controles y HUD**, arrastra la vista
  previa del anillo adonde quieras y cambia su tamaño (50–120 %), o ajusta **Tamaño de la rueda** y su posición
  horizontal y vertical en **Controles** › **Botones en la pantalla** (cómodo con mando o teclado). **Restablecer** la
  vuelve al centro y al 100 %. Su botón se sigue moviendo y agrandando como cualquier control. Mientras no lo muevas, el
  botón ahora queda junto a la barra de objetos, siempre entero en la pantalla.

### Arreglado

- **Pantalla única, la pantalla grande del pueblo:** cuando le devolvía los botones al juego para un menú propio del
  juego, la pantalla podía parpadear: por un momento no se veía ninguna de las dos. Ahora la pantalla táctil aparece
  sobre la principal de una, entera (el mismo cambio que en el MHXX, su Mapa del mundo).

## 1.2

Se instala encima de la 1.1. **No hace falta volver a crear el código del juego.**

La 1.2 trae la rueda de objetos, la actualización desde la app, khorne-ports para tus partidas, la búsqueda en las salas
públicas y los arreglos de lo que reportaron en #mh-bug-reports después de la 1.1. La librería de código es la misma de
la 1.0.2.6 a la 1.1. En el teléfono, instálala encima de la app que tienes: tu partida, tus ajustes, tus perfiles de
controles y tu librería quedan como están. En PC, descomprime `MH3U-PC-1.2.zip` encima de tu carpeta del MH3U: el código
del juego que creaste sigue sirviendo, y tu partida queda en `%APPDATA%\MH3U`. Esta todavía se instala a mano; desde la
1.2, la app oficial y la versión de PC oficial se pueden actualizar solas.


### Nuevo: controles

- **Rueda de objetos** (engranaje, **Controles**, **Botones en la pantalla**, **Rueda de objetos**, viene apagada): la
  bolsa como un anillo de 8 lugares, cada objeto siempre en la misma dirección, con los íconos, nombres y cantidades del
  juego. Se abre con su botón (mantener y deslizar hasta un objeto, o tocar y tocar un objeto), con una pulsación larga
  en la barra de objetos, con una tecla en PC (G, con el ratón) o con un botón del mando que elijas (con la palanca
  derecha). **Usar el objeto elegido en la rueda** (viene apagado) lo usa en el acto.
- **Perfiles de controles de otro port** (engranaje, **Controles**, **Perfiles de controles**, un perfil, **Importar de
  otro juego**): un perfil del port de MHGU, MHXX o MH4U que esté en este equipo (`Documents/<juego>/profiles`, la
  carpeta de khorne-ports, o un .zip que hizo su **Exportar**) pasa a este; se listan los controles que este juego no
  tiene. Cada port deja una copia de sus perfiles en `Documents/<juego>/profiles` para los otros.
- **La carrera trabada sigue** después de abrir y cerrar un menú (controles táctiles): la carrera trabada de la palanca y
  el botón de correr solo la retoman al cerrarse el menú. Con el menú abierto, la palanca mueve su cursor.

### Nuevo: la actualización, tus partidas, en línea

- **Actualizar desde la app** (solo la app oficial, Android y PC): cuando sale una versión nueva, la app la muestra al
  arrancar con su tamaño y **Ver cambios**; **Actualizar** la descarga de Releases de este proyecto, comprueba su
  SHA-256 y que esté firmada con la clave oficial, copia tu partida a las copias de respaldo y la instala (engranaje,
  **Sistema**, **Buscar ahora** busca en el acto). Android te pide confirmar, y la primera vez que dejes a la app
  instalar apps. Si Play Protect pregunta, toca **Más detalles** y después **Instalar sin analizar** (o **Instalar de
  todos modos**, según el teléfono), o **Analizar app** si lo prefieres; si frenó la instalación, **Reintentar** en la
  pantalla de la app vuelve a preguntar sin descargar nada. En PC (**F1**, **Sistema**, **Buscar ahora**) se comprueba el
  zip, el juego se cierra, `MH3U-updater.exe` pone los archivos nuevos (nunca tus partidas, ajustes, mods ni el código
  del juego; si algo falla, todo vuelve como estaba) y el juego se abre otra vez. Una copia firmada con otra clave sigue
  con el aviso que abre la página de la versión.
- **khorne-ports** (engranaje, **Sistema**, **Tu partida**, **Carpeta de partidas**, **Usar khorne-ports
  (sincronizar)**; Android y PC): una carpeta para las partidas de todos los ports, `khorne-ports/MH3U`, para que una app
  de sincronización la lleve entre tus PC y teléfonos. Antes se copia y se comprueba tu partida, con un respaldo. Si la
  carpeta ya tiene otra partida, se muestran las dos y eliges. Si otro port ya usa khorne-ports, el inicio lo ofrece.
  **Sincronizar entre dispositivos** explica el resto.
- **Salas públicas** (engranaje, **Multijugador**): todas las salas de este juego, no solo 40, con **Buscar** (parte del
  nombre de una sala o de su anfitrión), **Mostrar** (con lugar libre, sin contraseña) y páginas de 10. Solo aparecen
  las salas de MH3U.
- **Límite de calor: Sin límite** (engranaje, **Gráficos y audio**, y la pantalla de creación), además de Normal y Alto
  (ventilador), con su aviso en rojo: el equipo puede calentarse mucho y gastar mucha más batería. Bajo tu riesgo.

### Arreglado

- **Un botón combinado A+X+R corriendo** hacía primero X y A y un momento después R: ahora los tres juntos, como con R
  mantenido.
- **El juego se cerraba en cada arranque después de prender un truco** (uno hecho para otra versión del juego): la
  pantalla de error dice que había un truco encendido y ofrece **Apagar los trucos y volver a abrir**.
- **Texturas rotas después de una misión** (ruido de colores en el piso, cielo magenta), como se vio en el port de MHXX,
  que comparte con este el código de dibujo: una imagen que el juego dibujó al terminar la misión podía volver a
  escribirse encima de texturas cargadas en el mismo lugar. A confirmar por los jugadores.
- **Placas Confirmar y Volver:** un toque rápido ya no se pierde. Con pantalla única también salen donde la pantalla
  táctil se trae sobre el juego para un menú (la selección de personaje, el título), y en la tarjeta del mostrador de
  misiones, nunca sobre la caja de charla.
- **Las líneas del chat en japonés** (de un jugador del MHXX) salían como cuadros: ahora sus kana en romaji (las fuentes
  de la app no tienen japonés).

## 1.1

Se instala encima de la 1.0.2.7. **No hace falta volver a crear el código del juego.**

La 1.1 trae las sugerencias elegidas de #mh-suggestions y los arreglos de lo que reportaron en #mh-bug-reports después de
la 1.0.2.7. La librería de código es la misma de la 1.0.2.6 y la 1.0.2.7. En el teléfono, instálala encima de la app que
tienes: tu partida, tus ajustes, tus perfiles de controles y tu librería quedan como están. En PC, descomprime
`MH3U-PC-1.1.zip` encima de tu carpeta del MH3U: el código del juego que creaste sigue sirviendo, y tu partida queda en
`%APPDATA%\MH3U`.

### Nuevo: controles

- **Una imagen en cada botón:** las pestañas del pad del menú (L y R) y SELECT también llevan imagen, y el editor mueve
  y cambia el tamaño de las pestañas y de SELECT por separado.
- **Juegos de imágenes, por nombre y por arma:** una imagen con el nombre de un botón va sola a ese botón al agregarla:
  `<botón>.png`, como `attack.png`, `dodge.png`, `guard.png`, `sheathe.png`, `stick.png`, `stick_knob.png`,
  `menupad.png`, `ml.png` o `combo1.png` (la ventana **Imagen** del editor dice el nombre de cada botón). Con un arma
  adelante, `<arma>-<botón>.png`, se ve solo con esa arma en la mano: `gs`, `ls`, `sns`, `db`, `hammer`, `hh`, `lance`,
  `gl`, `sa`, `lbg`, `hbg`, `bow` (por ejemplo `gs-attack.png`, `bow-fire.png`). En Android la pantalla de
  imágenes agrega una carpeta entera de una vez; en PC eliges varios archivos. Los nombres son los mismos en los ports
  de MHGU, MHXX, MH3U y MH3U, así un juego se puede compartir; exporta un perfil para compartirlo con sus imágenes.
- **Letras sobre una imagen:** **Letras** de cada botón (en la ventana **Imagen**) dibuja sus letras, como "A+X", sobre
  tu imagen.
- **Perfiles de controles con nombre:** la página de un perfil tiene **Nombre**, y el nombre se ve en las listas (Arco,
  Lanza, Emulador...).
- **Botón de correr solo** (engranaje, **Controles**, **Botones en la pantalla**, viene apagado): un toque arranca una
  carrera que sigue sola; otro toque, la palanca, el arma o un menú la terminan.
- **ZR abre el chat en los pueblos:** la ZR táctil en un pueblo abre el chat con el teclado, para escribir una línea en
  el acto. En una misión funciona como antes.
- **El pad del menú con la opacidad de los controles:** en el modo de pantalla única, el pad del menú y sus pestañas se
  dibujaban con un tercio de la fuerza sobre los menús del juego, y costaba verlos.
- **Confirmar y Volver en menús** (engranaje, **Controles**, **Botones en la pantalla**, viene activado): con un menú
  del juego abierto y la pantalla táctil oculta, dos placas, **Volver (B)** y **Confirmar (A)**. No salen donde la
  pantalla ya tiene esos botones. En el modo de pantalla única también salen (START, las listas), junto a la línea de
  ayuda.

### Nuevo: gráficos

- **SGSR 1** en el **Filtro de escalado** (engranaje, **Gráficos y audio**): Snapdragon Game Super Resolution 1 agranda
  la pantalla de arriba en una sola pasada, más liviano que FSR 1, en cualquier GPU. **Nitidez de SGSR 1** elige qué
  tan nítidos quedan los bordes (80 % de fábrica). En el teléfono el filtro también tiene **Píxeles nítidos**, como en
  PC.
- **Resolución 3D por encima de la pantalla:** 125, 150 y 200 % (supersampling), en rojo y con un aviso: más GPU y
  memoria; puede bajar los FPS, calentar el teléfono o cerrar el juego, bajo tu responsabilidad.
- **Viñeta** (engranaje, **Gráficos y audio**, **Color**, viene apagada): las esquinas de la pantalla de arriba más
  oscuras, de 0 a 100. Nunca sobre la pantalla táctil ni el menú de la app.
- **Límite de calor** (Android; engranaje, **Gráficos y audio**, y en la pantalla de creación, el mismo ajuste):
  **Normal**, como viene, para teléfonos, o **Alto (ventilador)**, con un aviso, solo para equipos con ventilador como
  las consolas portátiles. Con Alto el juego no manda sus hilos a los núcleos de ahorro y sube los relojes antes, y la
  creación en el teléfono aguanta un escalón de calor más y pausa con la batería a 52 °C en vez de 47 °C. En un
  teléfono sin ventilador puede calentarse demasiado y gastar la batería más rápido.
- **Tamaño del contador de FPS:** Chico, Mediano (como viene) o Grande, como en el port de MHGU.

### Nuevo: ayudas de caza, en línea, tus archivos

- **Árbol de armas: mostrar lo que sigue** (engranaje, **Gráficos y audio**, **Pantalla y HUD**, **Ayudas de caza**,
  viene apagado): el árbol de armas nombra cada mejora de la línea, con sus datos y materiales, en vez de un "?"
  después del paso siguiente.
- **Invitar desde el chat:** las opciones del chat (su engranaje) tienen **Invitar a esta sala**, y tus amigos entran
  con un toque. **Entrar a esta sala** sale solo en las líneas de este juego, y el chat nombra los juegos igual en
  los cuatro ports.
- **Una pregunta por los mods antes de jugar en línea** (engranaje, **Multijugador**, **Avisar de los mods**, viene
  activado): una vez por sesión, antes de entrar o crear una sala o un hub, nombra los mods y trucos que tienes activos
  (los demás cazadores ven lo que cambian): **Apagar los trucos y seguir**, **Seguir con ellos** o **Cancelar**. Nunca
  te impide jugar en línea.
- **La ventana del chat** cambia de tamaño desde cualquiera de las dos esquinas de abajo, cada una del tamaño de un
  pulgar.
- **Copia de tu partida** (Android): en el primer arranque después de instalar o actualizar, y una vez por día mientras
  tu partida está en la carpeta propia de la app (desinstalar la borra), una copia va a `Documents/MH3U/backups` (sin
  acceso a esa carpeta, a `save_backups` de la app). Se guardan las últimas 5 de cada tipo.
- **Carpeta visible** (Android; en la pantalla de creación): `Documents/MH3U`, o una carpeta que elijas, guarda las
  descargas del creador (`tools`: Python y Zig no se vuelven a bajar después de **Borrar las herramientas**, de
  reinstalar, o en otro teléfono con una copia de la carpeta), copias de los registros (`logs`) y las copias de tu
  partida (`backups`). Android/data no se puede abrir en la mayoría de los teléfonos; esta carpeta se abre con
  cualquier administrador de archivos. Necesita acceso a todos los archivos (Android 11 o más nuevo) o el permiso de
  almacenamiento (Android 10 o más viejo); sin él todo queda en la carpeta de la app, como antes.

### Arreglado

- **El teclado del teléfono cerraba el juego en Android 10 y 11** (el chat, el nombre de un hub local, el nombre del
  personaje): la primera tecla llamaba a algo que Android tiene recién desde la 12. A confirmar en esos teléfonos.
- **Mapear un mando:** mientras se mapeaba, la A del mando hacía de Volver y la B elegía Omitir. El menú ya no lee el
  mando que estás mapeando.
- **30 FPS se sentía entrecortado en Android 12 o más nuevo:** la app le pedía 30 Hz a la pantalla, y algunos teléfonos
  pasaban de 30 a 60 Hz cada tanto. Ahora nunca pide menos de 60 Hz, como el modo de pantalla que elige la app.
- **Adreno 610 más lenta desde la 1.0.2.7 (30 → 20 FPS):** el piso de 3x de la Corrección de Adreno se aplica solo con
  sus drivers V@05xx, donde se perdía la GPU; con un driver más nuevo (V@0615) la resolución 3D es la que eliges. El
  registro dice el driver.
- **Pantalla única, la pantalla táctil sobre el juego en un aviso** (la bolsa llena, issue #14): desde la 1.0.2.7 ya no
  parpadeaba, pero quedaba encima del juego. Un menú del juego que viene y se va ahora es un aviso, y la pantalla táctil
  no se trae sobre el juego por él; un menú que se queda un segundo se muestra.
- **Pantalla ancha (20:9), START > Info > Equipo en una misión:** el ícono del arma, su barra de filo y las ranuras se
  iban al borde izquierdo, sobre los rótulos. Ahora quedan en su panel; el HUD sigue en los bordes.
- **En línea, Sincronizar monstruos chicos:** cada monstruo pequeño recupera su estado en el mismo cuadro en que cambia
  tu zona (la revisión era cada 33 ms, y el MH3U suelta los monstruos pequeños de la zona vieja 2 a 4 cuadros después
  del cambio, así que podía llegar tarde). A confirmar por quienes veían el cierre en línea.
- **La pantalla de creación y los avisos:** el texto de un botón ya no se corta; el botón crece con él.

## 1.0.2.7

La 1.0.2.7 arregla lo que reportaron en #mh-bug-reports después de la 1.0.2.6. **No hace falta volver a crear el código
del juego:** la librería de código es la misma de la 1.0.2.6. En el teléfono, instálala encima de la app que tienes: tu
partida, tus ajustes, tus perfiles de controles y tu librería quedan como están. En PC, descomprime
`MH3U-PC-1.0.2.7.zip` encima de tu carpeta del MH3U: el código del juego que creaste para la 1.0.2.6 sigue sirviendo, y
tu partida queda en `%APPDATA%\MH3U`.


### Arreglado

- **En línea, un cierre al cambiar de zona con Sincronizar monstruos chicos activado:** la sincronización dejaba sus
  marcas en los monstruos chicos de la zona de la que salías, y el juego podía cerrarse al descargarlos. Ahora solo se
  sincronizan los monstruos chicos de tu propia zona, solo mientras hay otro cazador ahí, y cada uno recupera su estado
  apenas sales. Sincronizar monstruos chicos sigue activado como viene.
- **Pantalla única con la táctil oculta se sentía trabada:** en una misión, la app a veces tomaba una imagen de la
  pantalla de arriba por una de la táctil oculta y la dejaba afuera, así que más o menos 1 cuadro de cada 4 repetía el
  anterior. Ahora esas imágenes se dibujan: a 30 FPS los tirones largos (de más de 50 ms) son de 2 a 4 veces menos, tan
  parejo como con la táctil a la vista.
- **El contador de FPS dice las imágenes que ves:** cuando llegan a la pantalla menos de las que hace el juego, muestra
  las dos cosas, por ejemplo "30 FPS (21 mostrados)".
- **Adreno 618 y Adreno 610 con el driver del sistema (Vulkan 1.1):** el 618 dibujaba barras y bloques de colores sobre
  la imagen 3D con una resolución 3D baja (#112), y los 610 se cerraban por GPU perdida, casi siempre a 1x o 2x. Ahora
  los dos tienen el piso de 3x de la Corrección de Adreno, como el 619. En el 610 cuesta algo de velocidad: si tu
  teléfono no muestra barras y no se cierra, puedes apagarla (engranaje, **Gráficos y audio**, **Avanzado**,
  **Corrección de Adreno**: No). Un driver propio (Turnip) no cambia.
- **PowerVR GM9446, pantalla negra con sonido:** sus búferes de imagen compartidos llegaban vacíos, así que ahora las
  pantallas llegan a la pantalla del teléfono como píxeles leídos. A confirmar por quienes tienen esa GPU.
- **Huawei Maleoon 910, un cierre mientras se arman los gráficos:** su compilador cerraba el juego al armar varios
  gráficos a la vez; ahora se arman de a uno, como en PowerVR.
- **Un menú que titilaba o mostraba una imagen vieja:** un menú que cambia pocos bytes de lo que dibuja (las
  estadísticas del arma, por ejemplo) podía pasar sin que se notara el cambio. Ahora las piezas chicas se comparan
  enteras.
- **Hubs con datos móviles:** el nombre del servidor de hubs se busca con tiempo límite (si no responde, se usa la última
  dirección que anduvo), se prueban todas las direcciones, un intento fallido se repite a los 5, 10 y 20 segundos y
  después cada 30, y el registro dice por qué falló.
- **Crear en este teléfono y el calor:** un teléfono caliente ahora crea más despacio (menos trabajos a la vez) en vez de
  pausar para siempre. Solo pausa con la batería a 47 °C, hasta 5 minutos, y **Seguir igual** sigue en el acto. Si
  Android detiene la app durante la creación, vuelve a empezar sola (hasta 3 veces), y al abrir la app de nuevo.
- **Lo que escribes no va al registro:** mientras escribes, el registro ya no anota las teclas, y nunca letras, números ni
  signos.
- **Las barras del sistema se vuelven a ocultar después de una notificación,** en los teléfonos donde quedaban a la vista:
  cuando el juego recupera el foco, o en 3 segundos como mucho (no en ventana ni en pantalla dividida).
- **Mandos:** uno que se llama "Consumer Control" pero tiene sticks y ABXY cuenta como mando, y un mando en modo teclado
  se avisa.
- **Quitar un mando mientras juegas ya no cierra el juego.**
- **Táctil, deslizar desde R:** deslizar desde R a otro botón lo aprieta en el acto (antes esperaba 300 ms).
- **Pantalla única, una táctil que parpadeaba:** un menú del juego que aparece y desaparece rápido ya no hace parpadear
  la táctil.
- **Táctil, las flechas de la barra de objetos** traen cada una el objeto de su lado (estaban al revés).
- **Táctil, R mientras corres:** un control que aprieta R mientras la carrera del stick lo mantiene llega al juego como
  una pulsación nueva.
- **Mover el HUD:** las barras de vida de los monstruos se arrastran desde donde se dibujan.
- **Archivos del juego:** una copia cifrada o cortada se avisa antes de crear, con qué hacer, y una librería hecha para
  otro juego, versión o actualización lo dice.
- **PC:** en Proton o Wine (Steam Deck, Linux) el creador del código del juego corre desde una carpeta propia y dice
  claro cuando no puede correr; donde el sistema no tiene la espera del refresco vertical, el ritmo sigue la frecuencia
  del monitor; y una ventana que queda negra un minuto pasa a mostrar la imagen de otra forma.
- **Taberna, un cierre al entrar:** una partida con el tipo de cuerpo fuera del rango del juego lo cerraba ahí; ahora se
  lee bien y entras.
- **Generación de cuadros, una mancha al lado del cazador en movimiento:** donde el cazador o un monstruo se mueve para
  un lado y el suelo para otro, cada píxel de la imagen hecha ahora toma el movimiento que le corresponde, así el suelo
  ya no se arrastra con ellos. Con las mismas imágenes, alrededor de una quinta parte menos de zonas mal hechas.
- **Adreno 650 y otras con un driver del sistema con Vulkan 1.1, rectángulos en el resplandor (bloom):** ahora cada
  pasada cubre su imagen entera. A confirmar por quienes tienen esa GPU.
- **De vuelta al driver de GPU del sistema después de uno propio** salía la pantalla de error hasta borrar a mano
  `user/cache/pipelines/driver-*.bin`: ahora las pipelines que guarda el driver quedan para el driver que las hizo, y el
  archivo de otro driver se borra solo. El primer arranque después de actualizar las vuelve a hacer una vez.
- **Pantalla de archivos del juego después de actualizar:** el aviso de una librería de código de otra versión ahora
  dice por qué (cada versión trae su propio código del juego) y te lleva a **Crear en este teléfono**.
- **Registros:** menos líneas repetidas (el "Not connected yet" de la red local unas pocas veces, las direcciones que
  faltan en una sola línea), y un minuto sin imagen con el juego ocupado dice dónde estaba el juego.

## 1.0.2.6

**Crea tu librería de código de nuevo.** A diferencia de la 1.0.2.5, esta versión necesita una nueva: ahora los
monstruos chicos se sincronizan en línea y las misiones de Moga llegan a Puerto Tanzia (más abajo), y eso cambia el
código del juego. La primera vez que abres la 1.0.2.6, la app dice que tu librería es de otra versión: toca **Crear en
este teléfono**. En PC, `MH3U.exe` dice lo mismo: toca **Crear el código del juego en esta PC** y después **Crear** (las
herramientas ya están si la creaste en esta PC antes). Tu partida, tus ajustes y tus perfiles de controles quedan como
están.

La 1.0.2.6 trae a Puerto Tanzia las opciones en línea del MHGU para Android, una comodidad del port del MHXX, menos
gráficos armados de nuevo, Mipmaps y menos trabajo para el renderer.

### En línea, como en el MHGU para Android (engranaje, **Multijugador**)

- **Vida de los monstruos** (una página nueva): la vida de los monstruos grandes en las misiones de Puerto Tanzia según la
  cantidad de cazadores en la misión, un valor para 1, 2, 3 y 4 cazadores (x1.00 es la del juego, como viene). Se aplica
  desde la próxima misión. En el puerto de otro se usan los valores de su anfitrión, así todos pelean contra el mismo
  monstruo (entre jugadores de esta app; quien juega con Azahar ve la vida del juego). Las misiones de Moga jugadas en
  Moga quedan como en el juego.
- **Misiones de Moga en Puerto Tanzia** (activado como viene): L o R en la lista de misiones de un nivel en el mostrador
  del puerto muestra las misiones de la aldea Moga de ese nivel que tu partida tiene desbloqueadas (con los nombres y las
  marcas de cumplida del juego), para jugarlas con otros; L o R otra vez, las del puerto. Quien se une a una no necesita
  nada más. La vida de sus monstruos grandes: **Misiones de Moga en el puerto** (x2.00 como viene, en la página **Vida de
  los monstruos**) y después el valor de los cazadores.
- **Sincronizar monstruos chicos** (activado como viene): en una misión con otros, el primer cazador que llega a una zona
  mueve sus monstruos chicos y los demás ven los mismos en los mismos lugares. Antes cada teléfono movía los suyos, así
  que estaban en otro lugar en cada uno. Todos lo necesitan activado; apagado, cada uno mueve los suyos otra vez.

Las misiones de Moga en el puerto y los monstruos chicos son la razón de la librería de código nueva.

### Del port del MHXX

- **Comer y beber más rápido** (engranaje, **Juego**, **Comodidades**; apagado como viene): pociones, bebidas y carne tan
  rápido como con la habilidad Comer rápido, sin tenerla; **Más rápido aún** las acelera todavía más. Igual no se puede
  caminar mientras bebes. Reemplaza a los dos trucos para comer que las versiones anteriores sumaban a tus trucos: se
  sacan, y si uno estaba activado, la comodidad queda activada igual. (El Pasto y Saltar escenas con A del MHXX no tienen
  nada que hacer en el MH3U: ningún mapa tiene campos de pasto, y sus escenas son videos y escenas de cámara. No se
  muestran.)

### Gráficos

- **Menos gráficos armados de nuevo:** el juego carga sus programas de vértices uno encima del otro, así que un programa
  que venía después de uno más largo parecía nuevo, y los gráficos que lo usan se volvían a armar mientras la imagen
  esperaba. Ahora un programa se reconoce por la parte que el juego ejecuta, y la imagen es la misma. El primer inicio
  después de actualizar vuelve a armar la lista guardada de gráficos, una vez.
- **Mipmaps** (engranaje, **Gráficos y audio**; activado como viene): las texturas lejanas se dibujan con las copias más
  pequeñas que el juego trae de ellas, con los filtros y el nivel de detalle del propio juego, como las dibuja la
  consola: el suelo, las paredes y el pasto lejanos ya no titilan al mover la cámara. Apagado: cada textura a su tamaño
  completo, como antes. Se aplica al momento.
- **Menos trabajo para el renderer:** la parte del dibujo que corre en el procesador hace el mismo trabajo en menos tiempo
  (menos comprobaciones y copias por cada cosa que dibuja), y antes de usar una imagen la tarjeta gráfica ya no espera a
  una etapa de trabajo que el renderer nunca le da. La imagen es la misma. En un teléfono modesto (Moto g06) el MH3U
  muestra cerca de 12 % más cuadros; en uno que ya llega a la frecuencia de su pantalla no cambia nada.

### Arreglado

- **Terminar la espera, en línea, ahora espera a todos:** después de una misión con otros, mantener ZL+ZR (engranaje,
  **Juego**, **Terminar la espera (mantener)**) terminaba la espera solo de quien los mantenía: ese jugador pasaba a las
  recompensas mientras los demás seguían parados en el mapa, esperando. Ahora la espera termina cuando todos los
  jugadores de esta app en la misión mantuvieron los botones, como dice la ayuda de la opción y como en el MHGU para
  Android. Solo, sigue terminando en el acto.
- **Hubs con el servidor predeterminado:** el servidor de hubs predeterminado ahora es `meoli.viewdns.net`, que mantiene
  Klark231, un jugador de la comunidad (no este proyecto), y aloja los hubs del MH3U. El de antes, que mantienen
  jugadores del MHGU, solo lista los hubs del MHGU: respondía que la app usa otra versión y la app decía que "no
  respondió", así que los hubs del MH3U nunca anduvieron ahí. Si dejaste el predeterminado, la app pasa sola al nuevo;
  un servidor que escribiste queda como está. Un servidor que no aloja los hubs de este juego ahora lo dice (en
  **Comprobar el servidor de hubs**, al crear un hub y al entrar a uno) en vez de "no respondió".
- **PC, una carpeta con letras que no son del inglés:** con `MH3U.exe` en una carpeta cuya ruta tiene letras como é, ñ,
  cirílicas o japonesas, en un disco sin nombres cortos (8.3) de archivo (casi todos los que no son C:), el juego no leía
  las opciones que guarda en `user\mh4u.ini` (las comodidades, las ayudas de caza, el multijugador y el resto) y jugaba
  con las que vienen por defecto. Ahora las lee.

## 1.0.2.5

Se instala encima de la 1.0.2.1 y de la 1.0.2, y tu librería de código sigue sirviendo: no hace falta crearla de nuevo.

- **Menos trabajo para el teléfono en cada cuadro:** los modelos 3D del juego se volvían a copiar para la placa de video
  en cada cuadro, aunque casi todos no cambian de un cuadro al siguiente. Ahora cada uno se copia una vez y se vuelve a
  usar hasta que el juego lo cambia, y la imagen es exactamente la misma.
- **Las barras de vida de los monstruos ya no quedan debajo del contador de FPS:** en los teléfonos 20:9 el contador de
  arriba tapaba las barras. Donde se juntan, las barras ahora van justo debajo de él; en pantallas más angostas no
  cambia nada.
- **Acomodar el HUD para el táctil** (nuevo, activado por defecto: engranaje, **Controles**, **Controles táctiles**): con
  **HUD en los bordes de la pantalla**, el mapa de la zona iba al borde derecho, debajo de los botones de ahí. Mientras
  los controles táctiles están en la pantalla de un teléfono 20:9 o 19,5:9, el mapa ahora va a la izquierda de los
  botones de arriba a la derecha. Se sigue pudiendo mover en **Personalizar controles y HUD**. Desactivado, o con un
  mando, el mapa queda donde estaba.

## 1.0.2.1

Se instala encima de la 1.0.2, y tu librería de código sigue sirviendo: no hace falta crearla de nuevo.

- **Luz y sombras en pantallas anchas (20:9 o más):** en esas pantallas faltaban la luz del sol y las sombras (una imagen más
  oscura, sin sombras debajo de cazadores y monstruos): la imagen de arriba era demasiado alta para la memoria de video del
  propio juego. Ahora se dibuja con 520 filas como mucho y se ensancha a tu pantalla; a 19,5:9 o menos no cambia nada.
- **El modo gama baja ya no oscurece el juego:** el resplandor del MH3U es parte de su luz, así que el modo gama baja lo deja
  prendido. Si tenías el modo gama baja prendido, el resplandor se vuelve a prender una vez, en el primer inicio de la
  1.0.2.1.
- **El registro ya no crece sin control:** dos mensajes que lo llenaban (miles de líneas por minuto en algunos teléfonos) se
  dicen pocas veces con su cuenta, y el registro de una sesión se corta a los 16 MB.

## 1.0.2

La primera versión de MH3U para Android y PC: Monster Hunter 3 Ultimate, recompilado como MH4U para Android y PC, con todo
lo que tiene MH4U para Android y PC 1.0.2 que existe en MH3U. Empieza en la 1.0.2 para que los tres ports (MHGU, MH4U y
MH3U) vayan a la par desde ahora.

La release trae el APK, `MH3U-1.0.2.apk`, y la versión de PC, `MH3U-PC-1.0.2.zip`, cada uno con su SHA-256. Ninguno trae
nada del juego: la app y el programa crean el código del juego con tu propia copia, una vez (en el teléfono, alrededor de
una hora y media en uno de gama baja; en una PC, de 10 a 40 minutos).

### Qué necesitas

- Tu propia copia de Monster Hunter 3 Ultimate de EE. UU. (título 00040000000AE400), descifrada, como `.3ds` o `.cci`. No
  tiene actualización. La copia europea todavía no es compatible.
- Android 9 o más nuevo, de 64 bits, con Vulkan; o Windows 10 u 11, de 64 bits, con una placa de video con Vulkan.

### En Android

- **El código del juego se crea en el teléfono,** sin PC, como en el MH4U: **Cancelar**, **Seguir**, **Empezar de cero**.
- **La imagen:** la resolución de tu teléfono, pantalla ancha de 4:3 a ultra ancha con el HUD en los bordes, de 15 a 240
  FPS con el juego a su velocidad, **Ritmo estable**, **Modo gama baja** con **Tostadora** y **Ladrillo**, generación de
  cuadros, FSR 1, **Escalado rápido (más FPS)**, el filtro PS1, **Color** con tres presets, interruptores para sombras,
  efectos, cada filtro de pantalla y la reverberación, el campo de visión, packs de texturas HD (también KTX2 y a mitad de
  tamaño) y tu propio driver de GPU.
- **Modo de pantalla única como el del MH4U:** el propio juego dibuja los menús de la pantalla táctil en la principal,
  nítidos y al lado de lo que acompañan (el menú principal, la elección de partida, la creación del personaje, START y su
  Bolsa, las cajas de objetos, la caja de suministros, las tiendas con cuántos y el total, la herrería y la armería, los
  mostradores de misiones y el tablón de la Taberna, las recompensas, Cha-Cha y Kayamba, la granja), y se manejan con los
  botones, el pad de menú o deslizando; OK y Volver son A y B; nada tapa una charla, un cartel ni al cazador. El botón de
  la pantalla táctil la trae con los menús en ella.
- **La app con los colores del agua:** las opciones, los botones, el editor y las pantallas de la app en el verde mar y el
  dorado del ícono del MH3U.
- **Controles táctiles** hechos para el MH3U: los controles siguen al juego (la caza, los menús, las charlas, arcos y
  ballestas), el pad de menú (también en la caja de suministros, las recompensas y "Save your progress?"), la barra de
  objetos sin la cruceta, fijar al monstruo (también bajo el agua), el mapa de la zona como una pieza con la flecha del
  cazador y los íconos de los monstruos, cada parte del HUD movida, con otro tamaño u oculta con su marco justo encima en
  cualquier forma de pantalla, el tamaño del HUD, 10 perfiles (también como `.zip`), 15 botones combinados, Mantener, tus
  propias imágenes, apuntar con el giroscopio con una ballesta.
- **La cámara arriba y abajo también en tierra:** deslizar la mueve suave por las seis alturas del juego; bajo el agua gira
  hacia todos lados y te hace nadar arriba y abajo.
- **El HUD en 4:3** y con cualquier campo de visión, entero y en su lugar.
- **Teclado y ratón en el teléfono:** las teclas mantenidas caminan y giran, un ratón capturado gira la cámara.
- **Más parejo:** ya no están las paradas cortas del propio juego cada 15 segundos más o menos (al rehacer su sesión
  local), y el renderer deja afuera lo que dibujaría una pantalla táctil oculta.
- **Ayudas de caza** (opcionales): números de daño con los colores de **Por golpe**, las barras de vida de los monstruos
  con sus nombres, los monstruos en el mapa, el arco apuntado al monstruo.
- **Comodidades** (opcionales): recolectar todo de un toque o manteniendo A, moverse cancela el flex, B cancela el
  afilado, las recompensas sin límite de tiempo, ZL+ZR termina la espera, **Enviar todo a la caja**, trucos para comer y
  beber más rápido, y el árbol de armas de la herrería con los íconos del juego, desde las listas de Forjar y de Mejorar.
- **Partidas** desde Azahar, Citra, Checkpoint y JKSM, exportar, una carpeta de partidas propia con `save_backups`;
  misiones de evento; mods con su orden de carga y sus conflictos; trucos en el formato de Azahar.
- **Multijugador** en Puerto Tanzia: hubs en internet sin abrir puertos, salas en tu red y las de Azahar, teléfonos y PC
  juntos, el chat, una misión entera juntos. Los hubs y las salas del MH3U son propios: nunca se mezclan con los del MH4U.
  En el muelle, si la A del anfitrión muestra el nombre del otro cazador, un paso al costado la vuelve **Depart on Quest**.
- Verificar archivos del juego, la pantalla de error con Compartir registro, el juego espera mientras las opciones están
  abiertas y mientras la app no está a la vista, un acceso directo en el inicio, avisos de versiones nuevas.

### En PC (MH3U para PC)

- `MH3U.exe`, el programa del MH4U para PC 1.0.2 sobre el juego del MH3U: crea el código del juego por su cuenta con tu
  juego, con teclado y ratón (las teclas del MH4U para PC), cualquier ventana, hasta 240 FPS o sin límite, VSync, HDR, la
  pantalla táctil al lado del juego o el modo de pantalla única, F1 (las opciones de la app), F2 (tus controles), Discord
  con el lugar, la misión, los monstruos, tu arma y tu HR, mandos, y multijugador con teléfonos.

### Encontrado y arreglado al hacerlo (también en el código del MH4U, para su próxima versión)

- En algunos teléfonos (Android 15) el juego seguía corriendo detrás de la pantalla de inicio: ahora espera desde el
  momento en que la app deja de estar a la vista.
- Un anfitrión ahora saca a un jugador que se fue de una sala sin salir de la red (la app cerrada, un cierre por error, la
  red caída).
- El fondo de la pantalla de recompensas podía mostrar ruido cuando los shaders del juego todavía se estaban preparando.
- Un anfitrión podía cerrarse cuando un invitado se cortaba en una misión (la imagen detrás de la caja de suministros,
  escrita tarde sobre la memoria que el juego ya había dado a las armaduras de los cazadores): esa escritura tardía ahora
  deja como está lo que el juego escribió después.
- Después de mover una pieza en Personalizar controles y HUD el juego corre un momento más, así la pieza se dibuja donde
  está su marco; una tecla mantenida de un teclado en el teléfono ya no se suelta sola, y un ratón capturado gira para el
  lado correcto en Android 12 y 13.

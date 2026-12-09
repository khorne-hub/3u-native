# Changelog

[Español más abajo](#español)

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

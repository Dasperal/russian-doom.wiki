## Command line options

| Parameter | Description | Available in |
| --------- | ----------- |--------------|
| -h, --help | Show this help message | Doom, Heretic, Hexen, Strife |
| --Version     | Show version information | Doom, Heretic, Hexen, Strife |
| -lang &lt;lang&gt; | Принудительно установить заданный язык до загрузки конфигурационного файла и игнорируя значение из него. Язык позже можно будет изменить в меню Настроек. Поддерживаемые значения: \"en\ | Doom, Heretic, Hexen, Strife |
| -iwad &lt;path&gt; | Specify an IWAD file. &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic, Hexen, Strife |
| -file &lt;path&gt; ... | Load the given PWAD(s). &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic, Hexen, Strife |
| -deh &lt;path&gt; ... | Load the given dehacked patch(es). &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic, Strife |
| -nocheats | Ignore cheats in dehacked files | Doom, Heretic, Strife |
| -nodeh, -nodehlump | Don't load DEHACKED lumps from WADs | Doom |
| -nwtmerge &lt;path&gt; ... | Simulates the behavior of NWT's -merge option. Multiple files may be specified | Doom, Heretic, Hexen, Strife |
| -af &lt;path&gt; ... | Simulates the behavior of NWT's -af option, merging flats into the main IWAD. Multiple files may be specified | Doom, Heretic, Hexen, Strife |
| -as &lt;path&gt; ... | Simulates the behavior of NWT's -as option, merging sprites into the main IWAD. Multiple files may be specified | Doom, Heretic, Hexen, Strife |
| -aa &lt;path&gt; ... | Equivalent to \"-af &lt;paths&gt; -as &lt;paths&gt;\" | Doom, Heretic, Hexen, Strife |
| -scripts &lt;path&gt; | Specify &lt;path&gt; to level scripts. Development option | Hexen |
| -response &lt;path&gt; | Load extra command line arguments from the given response file | Doom, Heretic, Hexen, Strife |
| -gus_patches &lt;dir&gt; | Specify GUS patches location | Doom, Heretic, Hexen, Strife |
| -config &lt;path&gt; | Load configuration from the specified file, instead of the default | Doom, Heretic, Hexen, Strife |
| -savedir &lt;dir&gt; | Specify directory for savegames | Doom, Heretic, Hexen, Strife |
| -cdrom | Save configuration data and savegames in C:\\doomdata, allowing play from CD | Doom (Только на Windows) |
| -cdrom | Save configuration data and savegames in C:\\heretic.cd, allowing play from CD | Heretic (Только на Windows) |
| -cdrom | Save configuration data and savegames in C:\\hexndata, allowing play from CD | Hexen (Только на Windows) |
| -cdrom | Save configuration data and savegames in C:\\strife.cd, allowing play from CD | Strife (Только на Windows) |
| -loadgame &lt;slot&gt; | Load the game in savegame &lt;slot&gt; | Doom, Heretic, Hexen, Strife |
| -skill &lt;skill&gt; | Set the game skill, 1-6 (1: easiest, 6: hardest). A skill of 0 disables all monsters | Doom, Heretic, Hexen, Strife |
| -class &lt;n&gt; | Specify player class: 0 = fighter, 1 = cleric, 2 = mage, 3 = pig | Hexen |
| -map, -warp {&lt;x&gt; [&lt;y&gt;] \| E&lt;x&gt;M&lt;y&gt;} | Start a game immediately, warping to level E&lt;x&gt;M&lt;y&gt; (Doom 1) (default y = 1) | Doom |
| -map, -warp {&lt;x&gt; \| MAP&lt;x&gt;} | Start a game immediately, warping to level MAP&lt;x&gt; (Doom 2) | Doom |
| -map, -warp {&lt;x&gt; &lt;y&gt; \| E&lt;x&gt;M&lt;y&gt;} | Start a game immediately, warping to level E&lt;x&gt;M&lt;y&gt; | Heretic |
| -map, -warp [&lt;x&gt;] | Start a game immediately, warping to level with hxvisit &lt;x&gt; (default \"1\") | Hexen |
| -map, -warp MAP&lt;x&gt; | Start a game immediately, warping to level with map number &lt;x&gt; | Hexen |
| -map, -warp &lt;x&gt; | Start a game immediately, warping to level &lt;x&gt; | Strife |
| -episode &lt;n&gt; | Начать игру с эпизода &lt;n&gt; (1-3, 1-4 для \"The Ultimate Doom\ | Doom |
| -episode &lt;n&gt; | Start playing on episode &lt;n&gt; (1-3, 1-5 for \"Shadow of the Serpent Riders\") | Heretic |
| -nomonsters | Disable monsters | Doom, Heretic, Hexen, Strife |
| -respawn | Monsters respawn after being killed | Doom, Heretic, Hexen, Strife |
| -fast | Monsters move faster | Doom, Heretic, Hexen, Strife |
| -work | Set Rogue playtesting mode (godmode, noclip toggled by backspace) | Strife |
| -random | Items respawn at random locations | Strife |
| -turbo [&lt;x&gt;] | Turbo mode. The player's speed is multiplied by [x]%%. If unspecified, &lt;x&gt; defaults to 200. Values are rounded up to 10 and down to 400 | Doom, Strife |
| -vanilla | Activate vanilla gameplay mode. All optional enhancements will be disabled without modifying configuration files | Doom, Heretic, Hexen, Strife |
| -beta | Emulate Press Beta Doom version | Doom |
| -jaguar | Emulate Atari Jaguar Doom version | Doom |
| -pack &lt;pack&gt; | Явно задать \"mission pack\" для Doom II, вместо того чтобы определять его по имени файла. Поддерживаемые значения: \"doom2\ | Doom |
| -gameversion &lt;version&gt; | Эмулировать конкретную версию Doom. Поддерживаемые значения: \"1.666\", \"1.7\", \"1.8\", \"1.9\", \"ultimate\", \"doomse\", \"final\ | Doom |
| -v10override | Disable the check for the v1.0 IWAD file, even though it will almost certainly cause the game to crash | Hexen |
| -hhever &lt;version&gt; | Select the Heretic version number that was used to generate the HHE patch to be loaded. Patches for each of the Vanilla Heretic versions (\"1.0\", \"1.2\", \"1.3\") can be loaded, but the correct version number must be specified | Heretic |
| -gameversion &lt;version&gt; | Emulate a specific version of Strife. Valid values are \"1.2\" and \"1.31\" | Strife |
| -mb &lt;size&gt; | Specify the heap &lt;size&gt;, in MiB (default \"16\") | Doom, Heretic, Hexen, Strife |
| -setmem &lt;version&gt; | Задать эмулируемую версию DOS для случая эмуляции разыменования нулевого указателя. Поддерживаемые значения: \"dos622\", \"dos71\ | Doom, Heretic, Hexen, Strife |
| -donut &lt;x&gt; &lt;y&gt; | Use the specified magic values when emulating behavior caused by memory overruns from improperly constructed donuts. In Vanilla Doom this can differ depending on the operating system. The default is to emulate the behavior when running under Windows 98 | Doom, Strife |
| -spechit &lt;n&gt; | Use the specified magic value when emulating spechit overruns | Strife |
| -reject_pad_with_ff | Pad remaining space of the REJECT lump with 0xff | Doom, Heretic, Strife |
| -blockmap | (re-)create BLOCKMAP if necessary | Doom, Heretic, Hexen |
| -mmap | Use the OS's virtual memory subsystem to map WAD files directly into memory | Doom, Heretic, Hexen, Strife |
| -fullscreen | Run in fullscreen mode | Doom, Heretic, Hexen, Strife |
| -window, -nofullscreen | Run in a window | Doom, Heretic, Hexen, Strife |
| -width &lt;W&gt; | Specify the screen width, in pixels. Height is determent automatically. Implies -window | Doom, Heretic, Hexen, Strife |
| -height &lt;H&gt; | Specify the screen height, in pixels. Width is determent automatically. Implies -window | Doom, Heretic, Hexen, Strife |
| -geometry &lt;W&gt;x&lt;H&gt; | Specify the dimensions of the window. Implies -window | Doom, Heretic, Hexen, Strife |
| -1 | Don't scale up the screen. Implies -window | Doom, Heretic, Hexen, Strife |
| -2 | Double up the screen to 2x its normal size. Implies -window | Doom, Heretic, Hexen, Strife |
| -3 | Double up the screen to 3x its normal size. Implies -window | Doom, Heretic, Hexen, Strife |
| -devparm | Show console window and log more debug info | Doom, Heretic, Hexen, Strife |
| -nogui | Don't show error message dialog box | Doom, Heretic, Hexen, Strife |
| -nosound | Disable all sound output | Doom, Heretic, Hexen, Strife |
| -nosfx | Disable sound effects | Doom, Heretic, Hexen, Strife |
| -nomusic | Disable music | Doom, Heretic, Hexen, Strife |
| -novoice | Disable voice dialog and show dialog as text instead, even if voices.wad can be found | Strife |
| -nograph | Disable graphical introduction sequence | Strife |
| -flip | Flip player gun sprites (broken) | Strife |
| -noblit | Disable blitting the screen | Doom, Heretic, Hexen, Strife |
| -nomouse | Disable the mouse | Doom, Heretic, Hexen, Strife |
| -nograbmouse | Don't grab the mouse when running in windowed mode | Doom, Heretic, Hexen, Strife |
| -ravpic | Take screenshots when F1 is pressed | Heretic, Hexen |
| -playdemo &lt;demo&gt; | Play back the demo named &lt;demo&gt;.lmp. Demo lumps in working directory have priority over ones from wad files | Doom, Heretic, Hexen, Strife |
| -timedemo &lt;demo&gt; | Play back the demo named &lt;demo&gt;.lmp with uncapped tic rate. Demo lumps in working directory have priority over ones from wad files | Doom, Heretic, Hexen, Strife |
| -nodraw | Disable rendering the screen entirely in -timedemo mode | Doom, Strife |
| -record &lt;demo&gt; | Record demo to file &lt;demo&gt;.lmp stored into working directory | Doom, Heretic, Hexen, Strife |
| -recordfrom &lt;slot&gt; &lt;demo&gt; | Load the game in savegame &lt;slot&gt; and start recording demo to file &lt;demo&gt;.lmp stored into working directory. Equivalent to \"-loadgame &lt;slot&gt; -record &lt;demo&gt;\" | Heretic, Hexen |
| -maxdemo &lt;size&gt; | Specify the demo buffer size (KiB) | Doom, Heretic, Hexen, Strife |
| -strictdemos | When recording or playing back demos, disable any extensions of the vanilla demo format - record demos as vanilla would do, and play back demos as vanilla would do | Doom, Heretic, Hexen, Strife |
| -demoextend | Record or playback a demo without automatically quitting after either level exit or player respawn | Heretic, Hexen |
| -statdump &lt;file&gt; | Вывести статистическую информацию об уровнях, которые были воспроизведены, в указанный &lt;file&gt;. Выходные данные этого параметра совпадают с выходными данными из statdump.exe. Если в качестве аргумента &lt;file&gt; передан \"-\ | Doom |
| -longtics | Record or playback a demo with high resolution turning | Doom, Heretic, Hexen, Strife |
| -shortticfix | Smooth out low resolution turning when recording a demo | Heretic, Hexen |
| -autojoin | Automatically search the local LAN for a multiplayer server and join it | Doom, Heretic, Hexen, Strife |
| -connect &lt;address&gt; | Connect to a multiplayer server running on the given &lt;address&gt; | Doom, Heretic, Hexen, Strife |
| -drone | Join the server as an observer client | Doom, Heretic, Hexen, Strife |
| -solo-net | Start the game playing as though in a netgame with a single player. This can also be used to play back single player netgame demos | Doom, Heretic, Hexen, Strife |
| -server | Start a multiplayer server, listening for connections | Doom, Heretic, Hexen, Strife |
| -privateserver | When running a server, don't register with the chocolate-doom global master server. Implies -server | Doom, Heretic, Hexen, Strife |
| -dedicated | Start a dedicated server, routing packets but not participating in the game itself | Doom, Strife |
| -port &lt;port&gt; | Use the specified UDP &lt;port&gt; for communications (default \"2342\") | Doom, Heretic, Hexen, Strife |
| -servername &lt;name&gt; | When starting a network server, specify a &lt;name&gt; for the server | Doom, Heretic, Hexen, Strife |
| -nodes &lt;n&gt; | Autostart the netgame when &lt;n&gt; clients have joined the server | Doom, Heretic, Hexen, Strife |
| -ignoreversion | When running a netgame server, ignore version mismatches between the server and the client. Using this option may cause game desyncs to occur, or differences in protocol may mean the netgame will simply not function at all | Doom, Heretic, Hexen, Strife |
| -newsync | Use new network client sync code rather than the classic sync code. This is disabled by default because it has some bugs | Doom, Heretic, Hexen, Strife |
| -extratics &lt;n&gt; | Send &lt;n&gt; extra tics in every packet as insurance against dropped packets | Doom, Heretic, Hexen, Strife |
| -dup &lt;n&gt; | Reduce the resolution of turning by a factor of &lt;n&gt;, reducing the amount of network bandwidth needed | Doom, Heretic, Hexen, Strife |
| -cmdfrag | Sent out a frag count packet on every kill | Hexen |
| -avg | Austin Virtual Gaming: Levels will end after 20 minutes | Doom, Strife |
| -deathmatch | Start a deathmatch game | Doom, Heretic, Hexen |
| -altdeath | Start a deathmatch 2.0 game. Weapons do not stay in place and all items respawn after 30 seconds | Doom, Strife |
| -dm3 | Start a deathmatch 3.0 game. Weapons stay in place and all items respawn after 30 seconds | Doom |
| -randclass | In deathmatch mode, change a player's class each time the player respawns | Hexen |
| -timer &lt;n&gt; | For multiplayer games: exit each level after &lt;n&gt; minutes | Doom, Heretic, Hexen, Strife |
| -left | Run as the left screen in three screen mode | Doom, Strife |
| -right | Run as the right screen in three screen mode | Doom, Strife |
| -search | Query the chocolate-doom Internet master server for a global list of active servers | Doom, Strife |
| -query &lt;address&gt; | Query the status of the server running on the given IP &lt;address&gt; | Doom, Strife |
| -localsearch | Search the local LAN for running servers | Doom, Strife |

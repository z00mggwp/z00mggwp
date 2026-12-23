# Engin Davut Berk

I mostly build small programs that answer one annoying question: **why is this broken?** Part-time dev in Malatya, Türkiye.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/stuckat60"><img src="img/stuckat60.png" alt="stuckat60"></a><br><b><a href="https://github.com/z00mggwp/stuckat60">stuckat60</a></b><br>Why your 144 Hz monitor runs at 60, and a button to fix it.</td>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/wontscan"><img src="img/wontscan.png" alt="wontscan"></a><br><b><a href="https://github.com/z00mggwp/wontscan">wontscan</a></b><br>Why your QR code will not scan, before you print 5,000 of them.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/peephole"><img src="img/peephole.png" alt="peephole"></a><br><b><a href="https://github.com/z00mggwp/peephole">peephole</a></b><br>Which program used your microphone or camera, and when.</td>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/sesame-dpi"><img src="img/sesame-dpi.png" alt="sesame-dpi"></a><br><b><a href="https://github.com/z00mggwp/sesame-dpi">SesameDPI</a></b><br>Opens sites blocked by deep packet inspection, for all or only some apps.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/slowport"><img src="img/slowport.png" alt="slowport"></a><br><b><a href="https://github.com/z00mggwp/slowport">slowport</a></b><br>The USB socket, hub or cable that makes a fast disk slow.</td>
<td width="50%" valign="top"><a href="https://github.com/z00mggwp/paidfor"><img src="img/paidfor.png" alt="paidfor"></a><br><b><a href="https://github.com/z00mggwp/paidfor">paidfor</a></b><br>A receipt for your PC: which parts run slower than what you paid for.</td>
</tr>
</table>

The Windows programs also install with [Scoop](https://github.com/z00mggwp/scoop-bucket): 19 of them, one command each.

All free, no accounts. slowport has only been tried on USB 2 hardware so far, and stuckat60 not yet on a real 144 Hz monitor. If you have one, tell me how it went.

## Why is it broken?

### Windows and hardware

- [whowoke](https://github.com/z00mggwp/whowoke) tells what woke your Windows computer at night, and how to stop it. `Rust`
- [whopopped](https://github.com/z00mggwp/whopopped) tells which program stole your focus or flashed a black window. `C#`
- [itworkedyesterday](https://github.com/z00mggwp/itworkedyesterday) shows what changed on a Windows PC just before the trouble began. `PowerShell`
- [wontstart](https://github.com/z00mggwp/wontstart) tells why a Windows program does not start: missing DLL, Visual C++, .NET or `0xc000007b`. `C#`
- [whatlocks](https://github.com/z00mggwp/whatlocks) tells you which program keeps a file or folder open when Windows cannot delete it. `PowerShell`
- [undeletable](https://github.com/z00mggwp/undeletable) deletes files that Windows cannot delete because of their name, such as `nul`. `C`
- [whatgrew](https://github.com/z00mggwp/whatgrew) remembers your disk and tells which folders grew since last time. `C++`
- [fakestick](https://github.com/z00mggwp/fakestick) finds out whether a 2 TB USB stick really holds 2 TB. `C#`
- [whoselag](https://github.com/z00mggwp/whoselag) tells whether lag comes from your Wi-Fi, your provider or the server. `Go`

### Servers, Docker and Linux

- [ufwlied](https://github.com/z00mggwp/ufwlied) shows which Docker ports the internet can reach although your firewall says no. `Go`
- [losable](https://github.com/z00mggwp/losable) shows which data your Docker containers lose when they are recreated. `Rust`
- [slowstop](https://github.com/z00mggwp/slowstop) finds out why `docker stop` takes 10 seconds, and what to change. `Go`
- [keyrefused](https://github.com/z00mggwp/keyrefused) finds out on the server why it says "Permission denied (publickey)". `Shell`
- [sshdoctor](https://github.com/z00mggwp/sshdoctor) tells why a server refuses your SSH key, and the command that fixes it. `Shell`
- [certdoctor](https://github.com/z00mggwp/certdoctor) tells why a site opens in the browser but fails in curl, Java and Android. `Go`
- [whichblock](https://github.com/z00mggwp/whichblock) tells which nginx location answers an address, and why. `Perl`
- [portleak](https://github.com/z00mggwp/portleak) finds Docker ports that are open to everyone although your firewall is on. `Go`
- [whykilled](https://github.com/z00mggwp/whykilled) tells in plain words why Linux ended your program (`Killed`, exit code 137). `Rust`

### Code and databases

- [whyignored](https://github.com/z00mggwp/whyignored) tells you why your `.gitignore` does not work, and which line to change. `Perl`
- [whynoindex](https://github.com/z00mggwp/whynoindex) tells you why Postgres does not use your index, and what to do. `SQL`
- [ripple](https://github.com/z00mggwp/ripple) shows why a small change compiles half of your Elixir project again. `Elixir`
- [silentspring](https://github.com/z00mggwp/silentspring) finds `@Transactional`, `@Async` and other Spring annotations that silently do nothing. `Java`
- [sessionjam](https://github.com/z00mggwp/sessionjam) finds the PHP pages that make each other wait for the session. `PHP`
- [permblame](https://github.com/z00mggwp/permblame) shows which library brought each permission into an Android app. `Kotlin`
- [overpacked](https://github.com/z00mggwp/overpacked) finds the dependencies your Swift package downloads for nothing. `Swift`
- [whichplugin](https://github.com/z00mggwp/whichplugin) finds the WordPress plugin that slows down or breaks a site, without visitors noticing. `PHP`
- [whomapped.nvim](https://github.com/z00mggwp/whomapped.nvim) shows which Neovim plugin took your key, and which keys are slow because of another one. `Lua`
- [flashhog](https://github.com/z00mggwp/flashhog) shows what fills the flash and the RAM of an Arduino sketch, and what you can save. `Go`
- [wrongpin](https://github.com/z00mggwp/wrongpin) tells you while compiling that an ESP32 or Arduino pin cannot do what you want. `C++`

### Games and streaming

- [modmedic](https://github.com/z00mggwp/modmedic) looks into a Minecraft mods folder and tells which file keeps the game from starting. `Java`
- [whichjava](https://github.com/z00mggwp/whichjava) tells which Java a jar needs and which installed one can run it, also for Minecraft servers. `Java`
- [padproof](https://github.com/z00mggwp/padproof) is a Godot add-on that tells whether your menu can be played with a controller, as on a Steam Deck. `GDScript`
- [trojanoof](https://github.com/z00mggwp/trojanoof) is a Roblox Studio plugin that finds backdoors in free models. `Luau`
- [exportproof](https://github.com/z00mggwp/exportproof) is a Blender add-on that finds invisible faces, wrong scale and lost textures before you export to a game engine. `Python`
- [takecheck](https://github.com/z00mggwp/takecheck) is an OBS plugin that notices a muted microphone or a black picture while you record. `C++`

### Pictures, print, music and 3D

- [renderhog](https://github.com/z00mggwp/renderhog) finds what makes your Blender render slow, by rendering without it. `Python`
- [bleedcheck](https://github.com/z00mggwp/bleedcheck) is a Krita plugin that checks whether a picture is ready for the printer: bleed, resolution, colours, ink. `Python`
- [cutproof](https://github.com/z00mggwp/cutproof) checks in Inkscape whether a drawing is ready for the laser cutter: lines cut twice, open outlines, forgotten dots. `Python`
- [stlmedic](https://github.com/z00mggwp/stlmedic) tells why a 3D model does not print well, and repairs it. `Rust`
- [canyouplayit](https://github.com/z00mggwp/canyouplayit) is a MuseScore plugin that finds what no human can play: chords for three hands, notes without a breath. `QML`
- [fontgap](https://github.com/z00mggwp/fontgap) finds the characters in your translations and subtitles that your font cannot show, before your players see boxes. `Rust`
- [twinhues](https://github.com/z00mggwp/twinhues) finds the groups in a plot that look the same to colour blind people. `R`
- [clipvise](https://github.com/z00mggwp/clipvise) squeezes a video under the size limit of Discord or e-mail. `C++`

### Tables, subtitles and phones

- [oddcell](https://github.com/z00mggwp/oddcell) finds the cell in LibreOffice Calc that does not fit the ones around it. `Python`
- [sumthing-wrong](https://github.com/z00mggwp/sumthing-wrong) finds out why a LibreOffice sheet calculates something else than you think. `LibreOffice Basic`
- [csv-doctor](https://github.com/z00mggwp/csv-doctor) tells you which line of a CSV breaks the import, and writes a clean copy. `Python`
- [sub-fix](https://github.com/z00mggwp/sub-fix) repairs subtitles that are late, drifting or full of broken letters. `Python`
- [whosead](https://github.com/z00mggwp/whosead) names the Android app behind a pop-up ad. `Kotlin`

## In the browser

Nothing is uploaded, the files stay on your computer.

- [qr-forever](https://z00mggwp.github.io/qr-forever/): QR codes that do not expire
- [pdf-desk](https://z00mggwp.github.io/pdf-desk/): merge, split and rotate PDFs
- [exif-scrub](https://z00mggwp.github.io/exif-scrub/): remove the location from photos
- [fit-kb](https://z00mggwp.github.io/fit-kb/): get a photo under 200 KB for a form
- [cv-desk](https://z00mggwp.github.io/cv-desk/): write a CV and download it
- [typec-it](https://z00mggwp.github.io/typec-it/): plan a USB-C conversion for an old device
- [crumple](https://z00mggwp.github.io/crumple/): turn a picture into a moving paper cut-out
- [split-fair](https://z00mggwp.github.io/split-fair/) and [sub-tracker](https://z00mggwp.github.io/sub-tracker/): shared expenses, and what subscriptions cost a year

## Old favourites, repaired

The original projects are archived or have gone quiet. I fix bugs that were still open in their issue lists.

- [PySnooper](https://github.com/z00mggwp/PySnooper): the archived debugger that logs every line and variable. Now follows async code, and whole scripts without changing them. `Python`
- [PanModal](https://github.com/z00mggwp/PanModal): Slack's archived bottom sheet for iOS, which stayed empty since iOS 17.1. Works up to iOS 26 again. `Swift`
- [jsoniter](https://github.com/z00mggwp/jsoniter): the archived json-iterator for Go, without its crashes and wrong results. One line in go.mod, no code changes. `Go`
- [flexbox-layout](https://github.com/z00mggwp/flexbox-layout): Google's archived FlexboxLayout for Android, without its crashes in RecyclerView and with a gap. `Java`
- [draggable](https://github.com/z00mggwp/draggable): drag and drop for web pages. Works with the keyboard, and the item stays under the pointer on zoomed pages. `JavaScript`
- [terminalizer](https://github.com/z00mggwp/terminalizer): makes GIFs of your terminal. No Electron any more, so it installs in seconds and works in Docker. `JavaScript`
- [tui.editor](https://github.com/z00mggwp/tui.editor): Markdown and WYSIWYG editor for web pages. Works with React 18 and 19, and sends no statistics. `TypeScript`
- [nativefier](https://github.com/z00mggwp/nativefier): turns any website into a desktop app. Electron 45 instead of 25, find in page, and popups that sign-in pages need. `TypeScript`
- [labelImg](https://github.com/z00mggwp/labelImg): draws boxes on images for YOLO datasets. It no longer closes while you draw, and no longer spoils `classes.txt`. `Python`
- [ModernFlyouts](https://github.com/z00mggwp/ModernFlyouts): volume and lock key flyouts for Windows. The original can no longer be installed, this one is a folder you start. `C#`
- [win-vind](https://github.com/z00mggwp/win-vind): Windows with the keys of Vim. Accented characters can be typed, and a mistake in the settings no longer closes it. `C++`
- [bongocat-osu](https://github.com/z00mggwp/bongocat-osu): the cat that plays along on streams. Write `"W"` in the settings instead of `87`. `C++`
- [survey](https://github.com/z00mggwp/survey): terminal prompts for Go, now also in Git Bash, pipes and CI. `Go`
- [go-chart](https://github.com/z00mggwp/go-chart): charts in Go, with a script injection in SVG labels closed. `Go`
- [Eel](https://github.com/z00mggwp/Eel): desktop apps with Python and HTML. Other websites can no longer call your Python code. `Python`
- [fluent-ffmpeg](https://github.com/z00mggwp/node-fluent-ffmpeg): ffmpeg from Node.js, working with ffmpeg 7 and 8. `JavaScript`
- [push.js](https://github.com/z00mggwp/push.js): browser notifications, with clicks that work on Android. `JavaScript`

## Two Linux desktops

[GobbOS](https://github.com/z00mggwp/gobbos) is green and full of goblins, [MekOS](https://github.com/z00mggwp/mekos) is calm and also opens `.exe` files. Both are betas, so run them in a virtual machine.

## And the rest

<details>
<summary>Files, streaming and a game</summary>

- [photo-sorter](https://github.com/z00mggwp/photo-sorter) puts years of photos into date folders, shows the plan first and can undo it. `Python`
- [bitrot-watch](https://github.com/z00mggwp/bitrot-watch) finds files that silently broke before your backup copies the damage. `Python`
- [link-rot](https://github.com/z00mggwp/link-rot) finds broken links, images and anchors in your docs, also as a GitHub Action. `Python`
- [diskhog](https://github.com/z00mggwp/diskhog) shows what is filling your disk. One file to download. `C++`
- [nowplaying-overlay](https://github.com/z00mggwp/nowplaying-overlay) shows the song you are playing, with no API keys. `C#`
- [stream-chat-overlay](https://z00mggwp.github.io/stream-chat-overlay/) puts Twitch chat on screen with 7TV, BTTV and FFZ emotes.
- [chess-stream-overlay](https://z00mggwp.github.io/chess-stream-overlay/) shows live Chess.com and Lichess ratings.
- [Overlay Wizard](https://z00mggwp.github.io/obs-overlay-wizard/) makes a set of OBS overlays from five answers.
- [gobvoice](https://github.com/z00mggwp/gobvoice) turns your voice into a goblin, a robot or a far-away radio, for recordings and live. `Python`
- [storyreel](https://github.com/z00mggwp/storyreel) turns a story into a vertical video with voice and captions. `Python`
- [meltdown](https://github.com/z00mggwp/meltdown) is a game: three minutes alone with a reactor, in your terminal. `C`

</details>

<details>
<summary>Tools for coding agents and language models</summary>

- [ForkCode](https://github.com/z00mggwp/forkcode): coding agent for Windows with its own editor. Works with Ollama and most providers, and asks before it runs anything. `C#`
- [mcp-skim](https://github.com/z00mggwp/mcp-skim): MCP server that gives coding agents file outlines and compact search, so they read less. `npx mcp-skim`
- [mcp-probe](https://github.com/z00mggwp/mcp-probe): tests any MCP server and shows what its tools cost in tokens. `npx mcp-server-probe`
- [agentrules](https://github.com/z00mggwp/agentrules): one rules folder, synced to every coding agent's format. `npx @z00m/agentrules`
- [skillcheck](https://github.com/z00mggwp/skillcheck): security check for agent skills before you install them. `npx agent-skillcheck`
- [agent-lessons](https://github.com/z00mggwp/agent-lessons): lets an agent remember its past mistakes. `npx agent-lessons-mcp`
- [json-salvage](https://github.com/z00mggwp/json-salvage): repairs broken JSON from language models, with types.
- [logcloak](https://github.com/z00mggwp/logcloak): masks personal data and keys in logs and prompts.
- [strip-think](https://github.com/z00mggwp/strip-think): removes reasoning blocks from streamed model output.

</details>

If you want to help, there are [small issues to start with](https://github.com/search?q=user%3Az00mggwp+label%3A%22good+first+issue%22+state%3Aopen&type=issues). [@Ayushsingh0002](https://github.com/Ayushsingh0002) and [@AAD0098](https://github.com/AAD0098) have already sent pull requests, thank you.

![Profile views](https://komarev.com/ghpvc/?username=z00mggwp&label=profile+views&color=555555&style=flat)

# Omarchy Apple app spec

Version 0.9, 2 January 2027. First target: iPad 7 with Omarchy A 0.6.4.

**Must** is required. **Should** may be skipped with a written reason in the app's `docs/CONFORMANCE.md`.

The last column says how we know:

| Mark | Meaning |
|---|---|
| Device | Seen or measured on our iPad 7 |
| Source | Read in Omarchy A 0.6.4, its Camera app, or the tool's own documentation |
| Choice | Our decision, not a fact about the system |
| Open | Not proven yet. Help is welcome |

## 1. The device

Design for the weakest device you support, and measure on it.

| Fact about the iPad 7 | Value | How we know |
|---|---|---|
| Processor | Apple A10, 2 cores visible to Linux, ARMv8.0. No LSE atomics, no dot product | Device |
| Memory | 3 GB, shared with the graphics chip. About 2 GB is available with the desktop idle | Device |
| Memory page size | 16 KB, not the usual 4 KB | Device |
| Screen | 1620 x 2160 pixels at 60 Hz, scale 2, so 810 x 1080 logical pixels upright and 1080 x 810 on its side | Device |
| System bar | At the top, 26 logical pixels (52 device pixels) at the default text size. An app that is not full screen gets 1080 x 784 on its side and 810 x 1054 upright. Lay out from the window's size, not from these numbers | Device for the bar on its side; the rest is calculated |
| Desktop | labwc on Wayland, with a Quickshell shell. X11 programs are not a target | Device |
| Toolkit | Qt 6.12 is installed | Device |
| Graphics | PowerVR through Mesa. It is young, and one Mesa update broke it until the next | Device |
| Input | Multi-touch screen, Apple Pencil as a separate pen device, Home and volume buttons, cover sensor | Device, Source |
| Pencil | Position and tilt. **No pressure** yet: the Pencil sends it over Bluetooth, which the kernel does not support | Device, Source |
| Start | The installation we tested is tethered: after a shutdown it starts only with a computer attached. An app never restarts or shuts down the device | Device |

## 2. Framework

| No. | Rule | Why | How we know |
|---|---|---|---|
| FW1 | **Must** use Qt 6 and Qt Quick for the window, touch, text and drawing, unless the app documents why not | It is installed, it handles touch and the on-screen keyboard, and the system's own apps use it | Source |
| FW2 | **Must** keep the logic in a core without any user interface: document, game rules, simulation, files, undo | It can be tested on any computer without a screen, and the window can be replaced | Choice |
| FW3 | New cores **should** be written in [Blood](https://github.com/ShareX/blood) as a static library with a C interface. C++ is the fallback, behind the same interface | One language for our tools, with predictable memory use | Choice. Device: a drawing core in Blood 0.0.25 ran on the A10, gave the same picture as on a PC, and drew up to 30 % faster than the same core in C++ |
| FW4 | **Must not** use a web page, Electron, GTK or a Python window as the user interface | Start time and memory. A browser is the heaviest thing on the device | Source |
| FW5 | A small tool **may** be plain QML run by `qml6`, without a compiled part | No build step, and Omarchy A has a complete example | Source |
| FW6 | A toolkit of your own **must** listen for `wl_touch` | See TO1 | Source |
| FW7 | The C interface of a core **must** tell a crash from success. In Blood a crash inside an exported function normally returns 0, so 1 means success, and `blood_last_trap_code()` is checked on the same thread straight after each call. After a crash, stop saving and go back to the last good file | A failed save must not look like a good one | Device: a crash on purpose returned 0 with its code, and the program went on |

Blood's own `ui` package does not listen for touch on Wayland as of `6d06fcc00`, so it cannot be the window on a tablet yet.

## 3. Building

| No. | Rule | Why | How we know |
|---|---|---|---|
| BU1 | **Must** build for `-march=armv8-a`. Check the finished program, its bundled libraries and its language runtime for newer instructions | The A10 has neither LSE nor dot product instructions, and a program that uses one without asking first is stopped | Device (the processor's own feature list) |
| BU2 | With Blood, **must** set `BLOOD_CPU=generic`. Its default for Linux arm64 is ARMv8.2 with LSE and dot product | Blood's `c-host` example, built for `linux-arm64` with Blood 0.0.25, had 171 such instructions by default and none with `generic` | Device: the default build was stopped with an illegal instruction, the `generic` build ran |
| BU3 | **Must** align loadable segments to 16 KB or more, and never assume 4 KB pages. Ask with `sysconf(_SC_PAGESIZE)` | A 4 KB aligned library does not load. This is common in prebuilt downloads | Device (page size) |
| BU4 | **Must** build for `aarch64`, and **should** build for `x86_64` too, so that the app also runs on other Omarchy computers | One app for both, and quicker testing | Choice |
| BU5 | **Must** build on a computer or in CI, not on the iPad | It has no compiler by default, and adding one brings in more than a dozen packages to clean up | Device |
| BU6 | **Must** build a package from a pushed commit, never from a folder with unsaved changes | We had to ask around which commit a build on the iPad came from | Device |
| BU7 | If a C or C++ part computes pixels or a simulation that must match between computers, **must** build it with `-ffp-contract=off` | GCC merges float operations on ARM by default, and the results then differ from a PC | Device: with it, the PC and the A10 gave the same picture |

Check a finished program:

```sh
readelf -lW ./app | grep LOAD                    # last column: 0x4000 or more
llvm-objdump -d --mattr=+lse,+dotprod ./app |
  grep -cE '[[:space:]](ldadd|ldclr|ldset|ldeor|cas|casp|swp|sdot|udot)(a|l|al)?[bh]?[[:space:]]'
```

Use `llvm-objdump`: the plain `objdump` of an x86 computer cannot read ARM programs and then finds nothing. The second command prints 0, or a few. A few are normal with GCC: its atomic helper functions ask the processor first and have another path. The iPad's Camera app has 5 and runs well. Look at each one that is not in such a helper.

## 4. Touch and gestures

| No. | Rule | Why | How we know |
|---|---|---|---|
| TO1 | **Must** handle real touch events | The compositor turns off mouse emulation (`mouseEmulation="no"`). A window that knows only the mouse gets nothing from a finger | Source |
| TO2 | **Must** make targets at least 44 x 44 logical pixels, with space between them | Fingers | Source |
| TO3 | **Must not** depend on hover, right click, a scroll wheel or a keyboard. Each needs a visible touch equivalent | None of them exists on a tablet | Source |
| TO4 | **Must** keep controls and gestures away from the screen's edges. Start with 24 px on every side and check it on the device | The system's swipes start there, see below | Source. The 24 px are Choice |
| TO5 | **Must** act on what was shown when the finger went down, even if the content changed since | In a live view the thing under the finger changes while it is tapped | Choice, now in our Camera changes |
| TO6 | **Must** survive extra fingers, a resting palm, and a touch that the system cancels in the middle. A cancelled touch does nothing and leaves nothing half done | A system swipe takes a touch away from the app | Source |
| TO7 | **Should** wait for the first touch before anything starts moving on its own | A game can be lost before a hand is ready | Source |
| TO8 | **Should** also support mouse and keyboard, with the usual shortcuts | The same app runs on other Omarchy computers, and iPads have keyboards | Choice |

**Swipes that belong to the system**

| Where | What happens |
|---|---|
| Up from the bottom edge | Overview, and further up the home screen |
| In from the left edge | The app receives Alt+Left, which means Back |
| In from the right edge | The app receives Alt+Right, which means Forward |
| Down from the top edge, left two thirds | Notification center |
| Down from the top edge, right third | Control center |
| Four fingers up | Overview |

Make Alt+Left and Alt+Right do Back and Forward, or nothing. They must never lose work.

## 5. Pen

| No. | Rule | Why | How we know |
|---|---|---|---|
| PE1 | **Must** work with a finger alone. The Pencil is an addition | Not everyone has one | Choice |
| PE2 | **Must** treat pressure as something that may be missing. Use speed or tilt as a stand-in, and take real pressure when it comes | The Pencil reports no pressure here yet | Device |
| PE3 | A drawing app **should** offer pen only mode, where fingers move the view and never draw | It is the surest way to ignore a palm | Choice |

## 6. Window, rotation and look

| No. | Rule | Why | How we know |
|---|---|---|---|
| WI1 | **Must** lay out from the window's current size, and again whenever it changes. Never from a fixed size or from the name of the device | The window fills the space below the bar, turns with the device, and is smaller on a phone | Source |
| WI2 | **Must** work upright and on its side without losing state. A game **may** be designed for one of them, but stays usable in the other | The whole output turns and the user can lock it | Source |
| WI3 | **Must** draw at the screen's real resolution (scale 2) and use vector icons | Scaled pictures look soft | Device |
| WI4 | Tools **should** read the theme's colours from `~/.local/state/omarchy/current/theme/colors.toml`, by name, again when the app comes back to the front, with built-in colours if the file is missing. Games **may** have their own look | A theme change should show without a restart | Source |
| WI5 | Tools **should** use `JetBrainsMono Nerd Font` and square corners like the desktop | They look at home | Source |
| WI6 | **Must** show a picture at once when it starts, and say so if something takes longer than about a second | Otherwise people tap again | Choice |
| WI7 | Text **must** be at least 13 px with strong contrast, and colour is never the only sign of something | Readable at arm's length | Choice |
| WI8 | **Should** make every text translatable | | Source |

## 7. Text fields, keyboard and clipboard

| No. | Rule | Why | How we know |
|---|---|---|---|
| TE1 | **Must** use the toolkit's own text fields, and never open or close the on-screen keyboard itself | The system decides that from the field's focus and remembers it for each window | Source |
| TE2 | **Must** give every text field a touch way to paste: hold for a menu, or a Paste button. Password fields offer Paste only | The shell's own fields have none in 0.6.4. We could copy a Wi-Fi password but not paste it | Device |
| TE3 | **Must** keep the field in use visible when the keyboard is up, in both orientations | On its side the screen is only 810 px high | Choice |
| TE4 | **Must** make sure that copied text outlives the app. On Wayland the copy disappears with the app that owns it. `wl-copy` from `wl-clipboard` keeps it, and the package must then depend on it: it is not installed by default | We lost a copied password by closing the app | Device |
| TE5 | **Must** mark passwords and codes as sensitive when copying (`wl-copy --sensitive`), and hand them over on standard input, never as an argument | Arguments are visible to other programs, and clipboard tools may store copies | Source |
| TE6 | **Must** copy what the person needs, not the raw data behind it | Our first version copied a whole Wi-Fi code instead of its password | Device |
| TE7 | **Should** do the job instead of handing over text, where the system allows it. A Join button beats copy, switch, find the field and paste | Every step by touch costs time | Choice |

## 8. Speed, memory and battery

| No. | Rule | Why | How we know |
|---|---|---|---|
| PF1 | **Must** never block the window's thread. Files, devices, the network and heavy work go to other threads, and the answer comes back as a message | Opening a camera can take seconds | Source |
| PF2 | **Must** keep at most one piece of background work of a kind in flight and drop late results. No growing queues | Two cores. A queue turns a slow moment into a long one | Source |
| PF3 | **Must** check that a late result still belongs to what is on the screen before using it | Results arrive after a mode change, a stop or sleep | Choice, now in our Camera changes |
| PF4 | **Must** draw only when something changes, and stop timers and animations when nothing does | Battery and heat | Choice. Device: our game drew 0 pictures and used 0.0 % of the processor while nothing moved |
| PF5 | **Must** stop drawing, simulating and using devices while the window is hidden, and prove it with a counter in the log. Follow `QWindow::isExposed`, not `visibility`, which stays at full screen | Work that nobody sees still costs battery | Device: behind the home screen or another full-screen app, Qt reports the window as not exposed, and drawing stops by itself. Your own timers go on |
| PF6 | **Must** avoid copying full pictures. Share the one that is already there, and make it smaller away from the capture and window threads. Redraw only the part that changed | 1620 x 2160 at four bytes is 14 MB for each copy. Blending ten full layers over the whole screen took 94 to 118 ms on the processor, too slow for anything that follows a finger | Source, Device |
| PF7 | **Must** limit memory on purpose, including undo and caches, and say in the README how much the app uses | 3 GB is shared with the whole desktop, and the system ends programs when it runs out. Two of our apps needed more than 300 MB, see below | Device |
| PF8 | **Must** measure on the device, before and after a change, idle and in use. Figures from a laptop do not count | A change that is free on a laptop can cost half a core here. Our game used about 150 MB on a PC and 334 MB on the iPad | Device |
| PF9 | Anything that keeps drawing **must** run for minutes without the system slowing the processor. Check `/sys/class/thermal/cooling_device0/cur_state`: it stays 0. A steady 30 pictures a second is better than a hot 60. Limit the whole window, not one part of it: anything else that moves keeps it at 60 | From 80 degrees the processor is slowed step by step, to a tenth in our tests, and gets its full speed back only below 65. Our 3D game then took about 35 seconds to start instead of 3 | Device |

**Starting targets.** They are our choice. The first figures are below the table.

| What | Target |
|---|---|
| First picture after the tap | 2 seconds |
| While touching or drawing | 60 pictures a second, never under 30 |
| Finger to reaction | Within 50 ms |
| Idle and visible | Under 1 % of one core |
| Hidden | 0 pictures drawn |
| Memory | Under 300 MB, or the app's own limit with a reason |

**Measured on the iPad 7, 1 January 2027.** Short runs in the full screen with touches made up by the test, while other apps were open. The drawing test is a canvas of 2160 x 1620 with ten full layers and nothing else. The game is an early OmaSalon, 0.0.2.

| What | Drawing test | Game |
|---|---|---|
| Pictures a second in use | 60 | About 51, so below the target |
| Slowest 5 % between two pictures | 19 ms or more | 32 ms or more |
| Touch event to picture, middle value | 18 ms with a thin line, 34 ms with wide brushes | Not measured |
| Memory at most | 339 MB | 334 MB |
| Processor in use | Not measured | 50 to 58 % of one core |
| Visible and at rest | Not measured | 0 pictures, 0.0 % |

- **Touch to picture** starts when the app receives the touch and ends when it hands over the picture. The touch screen before it and the display after it come on top.
- **The processor slows down between pictures**, to as little as 172 MHz. This is probably why the game misses 60 although its work for one picture is small. It is not proven yet.
- **Saving 2 MB** to a new file, with flush and rename as in SL2, took about 20 ms. That is longer than one picture at 60 Hz, so it belongs on another thread (PF1).
- **Sound** reached the speaker 11 to 12 ms after the request from a stream that was already open, and 37 ms from a new one. These are the sound system's own estimates. Open the stream before it is needed.
- **Battery:** the gauge has a new value only about every 30 seconds. Measure for several minutes, or the figure is one reading.

**Hidden, start, long use and battery, 2 January 2027.** The 3D game is OmaSalon 0.1.0 in development: Qt Quick 3D, a room, a person and up to 900 strands of hair that move, full screen, playing by itself and held at 30 pictures a second.

| What | 3D game | OmaSalon 0.0.9 (flat) | Calculator |
|---|---|---|---|
| Start of the program to the first picture | 0.3 s | 0.4 s | 0.2 s |
| The same with no files in memory | 0.5 s | Not measured | Not measured |
| The same with no saved shaders | 0.7 s | Not measured | Not measured |
| Hidden behind the home screen | 0 pictures | 0.0 % of one core | Not measured |
| Hidden behind another full-screen app | Not exposed, pictures not counted | Not measured | Not measured |

- **Start** is counted from the program's start to the first picture it hands to the screen. The tap and the home screen's own work come on top, and the first picture may not be complete yet.
- **Hidden:** drawing stopped within half a second. The test's own timer kept running and used about 10 % of a core, so stop timers yourself (PF5). Three of our apps that had nothing to do used 0.0 to 0.1 % while hidden.
- **Warm:** over 7 minutes the 3D game kept 30 pictures a second, with the slowest 5 % at 37 ms or less, and the processor was never slowed. Its sensors stood at 61 to 70 degrees on average in the last three minutes. We stopped both long runs, after 4 and 7 minutes, when one sensor reached 78 for a moment. At 60 pictures a second the same game reached 81 within 12 seconds.
- **Battery:** playing took about 2.6 W more than the home screen with the same brightness, as the difference between two gauge readings on the same USB supply. What the iPad uses in all, unplugged, is not measured.

## 9. Graphics

| No. | Rule | Why | How we know |
|---|---|---|---|
| GR1 | **Must** draw through Qt's own graphics layer and not call OpenGL or Vulkan directly. Bake shaders with `qsb` for OpenGL ES and Vulkan | The system changes what is underneath: 0.6.4 uses OpenGL on Vulkan, and a change made after that release draws on Vulkan directly | Source |
| GR2 | **Must** start and stay usable when the graphics chip is not available and Qt draws on the processor | The desktop falls back to this by itself. A broken Mesa update did it to us | Device |
| GR3 | **Must not** set `QT_QUICK_BACKEND` or other graphics settings in the launcher entry of a packaged app | The system knows which one works and passes it on | Source |
| GR4 | **Must not** rely on a depth or stencil buffer. The session turns both off for Qt Quick (`QSG_NO_DEPTH_BUFFER`, `QSG_NO_STENCIL_BUFFER`). Clipping of turned items needs the stencil buffer, so use a mask or a shader | It saves tens of MB on small devices | Source |
| GR5 | **Should** keep effects simple: few full-screen layers, little blur, small textures | The chip is from 2016 and shares its memory | Choice |
| GR6 | **Should** run a simulation at a fixed time step, apart from the drawing | The same input gives the same result, which can be tested | Choice |
| GR7 | **Must** spend work and detail where the person looks: first what fills the screen and what they touch, last what is hidden, tiny or behind something. Before adding detail, look at it at the size and angle of real use. If nobody can see the difference, leave it out | Hidden detail costs the same heat as visible detail. In one game a beard had 15,500 triangles and each body about 30,000. With about 4,000 and 15,000, pictures at game size looked the same to us | Choice. Compared on a PC |
| GR8 | In a game, **must** draw what stands still once, as a picture, and draw it again only when it changes. Spend the saved time on what moves | The room can then have light, shadows and detail that the chip could not draw 30 times a second | Choice. Two of our games do it, one in a browser and one in Qt Quick 3D. What it saves was not measured by itself |

### 3D on the A10

Measured with a web game in Chrome 159, an exception to FW4. The first three points come from the chip and its driver, so check them in a native app too.

**In a native app** with Qt Quick 3D 6.12.1 and about 85,000 triangles in a picture, the chip kept up 60 pictures a second without edge smoothing, but got too hot within 12 seconds. At 30 it used about 24 % of one core and 175 MB. With edge smoothing and moving shadows it was too hot within 3 seconds. Drawing straight on Vulkan used about 40 MB less than OpenGL on Vulkan. Expressions as morph targets with positions **and** normals showed the wrong shape from the second target on, and positions alone were right.

- **Corners cost more than points.** An eighth of the drawing size changed almost nothing, and a quarter of the triangles in the hair halved the time of a picture. Count triangles first. The game now draws about 100,000 in a picture, at 28 to 31 pictures a second.
- **Edge smoothing (multisampling) cost about 40 ms a picture**, more than everything else together. Leave it off.
- Large text drawn by the graphics chip showed thin lines through the letters. Drawing it once on the processor and keeping the picture avoids that.
- Chrome's usual route, ANGLE on OpenGL on zink, crashes its graphics process in 3D pages with Mesa 27.0.0. `--use-angle=vulkan` has not crashed so far. Give such a game its own browser folder, or a Chrome that is already open ignores the setting.
- Chrome names its window itself, for a game at `localhost` `chrome-localhost__-Default`. Put that in the desktop file as `StartupWMClass`, or a second tap on the icon opens a second window (PA3).
- The iPad reports a mouse as well as touch. In a web page ask for `any-pointer: coarse`, not `pointer: coarse`.

## 10. Sleep, lock and saving

| No. | Rule | Why | How we know |
|---|---|---|---|
| SL1 | **Must** save continuously, in small steps. There is no Save button that people must remember | The device can sleep, run empty or close the app at any time | Choice |
| SL2 | **Must** write to a new file, flush it, then rename it over the old one | A stop in the middle then leaves the old file whole | Choice |
| SL3 | **Must** come back from sleep to the same state, and check again what may have changed: theme, network, sound, size, time | Sleep follows soon after the screen goes dark | Source |
| SL4 | An app that holds a device, such as the camera, **must** let it go before sleep with a logind delay lock, and take it back afterwards | An open camera stops the iPad from sleeping. logind waits at most 5 seconds | Source, Device |
| SL5 | **Must** use the Wayland idle inhibitor only while something really plays or runs, and end it at once afterwards | The iPad otherwise never sleeps | Source |
| SL6 | **Must** quit cleanly on `SIGTERM`, with everything saved | It is how a Linux session asks a program to end | Choice |
| SL7 | **Must** never restart, shut down, or reload the desktop | On a tethered iPad a shutdown needs a computer to recover | Device |

**Where things go**

| What | Where |
|---|---|
| Documents, drawings, saved games | `$XDG_DATA_HOME/<name>/` |
| Settings | `$XDG_CONFIG_HOME/<name>/` |
| Logs and window state | `$XDG_STATE_HOME/<name>/` |
| Anything that can be made again | `$XDG_CACHE_HOME/<name>/` |
| Pictures and videos that the person asked to keep | The Pictures and Videos folders, with a readable name and date |

Removing the package never removes the person's files.

## 11. Privacy and safety

| No. | Rule | Why | How we know |
|---|---|---|---|
| PR1 | **Must** work without a network and without an account, unless the network is the purpose | It is the person's own device | Choice |
| PR2 | **Must not** contain tracking, analytics or advertising | | Choice |
| PR3 | **Must** treat everything from outside as untrusted: codes, files, links, names of networks. Show it as plain text, with a limited length, and without control or text direction characters | It can be made to mislead | Source |
| PR4 | **Must** show where a link leads before it opens, never shorten the host name, and open only `http` and `https`. Nothing opens by itself | `bank.example@evil.example` leads to the second name | Source |
| PR5 | **Must not** start a shell with text from outside. Start programs with a list of arguments | | Source |
| PR6 | **Must not** write passwords, scanned codes, clipboard text, network names or document contents to logs, notifications or crash reports | Logs are shared when people ask for help | Choice |
| PR7 | **Must** run as the normal user. An app never asks for the administrator password | | Choice |
| PR8 | Screenshots in issues and documentation **must** use invented data | Our first useful screenshot showed a real network name | Device |

### Apps for children

| No. | Rule |
|---|---|
| CH1 | **Must** be playable without reading: icons, sounds and spoken prompts |
| CH2 | **Must** make targets at least 64 px, and ignore a resting palm |
| CH3 | **Must** make every choice reversible. There is no way to lose work or break something |
| CH4 | **Must** put links out, settings, sharing, deleting and saving to shared folders behind a check for a grown-up |
| CH5 | **Must not** have purchases, countdowns, limited offers or rewards for coming back every day |
| CH6 | **Must** keep photos and recordings on the device |
| CH7 | **Must** show people with different skin tones and hair, and have every tool work for all of them, where people appear |
| CH8 | **Should** be tried by children, with a parent present, before more is built on it |

These are our own rules, not legal advice. A public release for children needs a check of the law where it is offered.

## 12. Names, packages and releases

| No. | Rule | Why | How we know |
|---|---|---|---|
| PA1 | **Must** ship as a pacman package with its dependencies declared, including command line tools that it starts | The clipboard tool and the library that our camera work needed were not on the iPad | Device |
| PA2 | App id: `io.github.kovaforge.<name>` for our apps. The launcher entry, the icon and the window's app id use exactly this. In Qt, call `QGuiApplication::setDesktopFileName` | The home screen brings a running app back only if the names match. Otherwise a second tap starts a second copy. `org.orchardlinux.*` belongs to the system's own apps | Source |
| PA3 | **Must** run once. A second start brings the first window to the front | Two copies would write the same files | Source |
| PA4 | **Must** include its own scalable icon that is clear at small sizes on light and dark backgrounds | | Source |
| PA5 | Our own apps use plain versions, such as `0.1.0-1`. Our builds of somebody else's app use `<their version>+kovaforge.<N>`, such as `0.1.2+kovaforge.2-1` | It shows whose build is running, and pacman sorts it correctly | Device |
| PA6 | **Must** raise the version for every build that reaches a device, and never use a number twice | Otherwise nobody can tell which one is installed | Device |
| PA7 | **Must** install with `pacman -U`, keep the previous package for undo, and write down the undo steps | Undo has to work without a network | Device |
| PA8 | **Must** include the licence, and the origin and licence of every picture, sound and font | | Choice |
| PA9 | **Must** leave other packages, system settings and the desktop alone | | Choice |
| PA10 | **Must** settle the public name before the first package that holds real work. The name is in the app id, the package name and the data folder | A later change means moving people's files | Choice |

## 13. Where this differs from Omarchy A's guide

| Subject | Omarchy A's guide | Here | Why |
|---|---|---|---|
| Devices | Every device, with 32-bit and 1 GB phones | iPads with a 64-bit chip first. Others are welcome | It is what we can test |
| Quick personal apps | QML installed in the home folder | Packages | Updates, undo and removal work like the rest of the system |
| `QT_QUICK_BACKEND=software` | Set in the example's launcher entry, for devices without a graphics driver | Not set | The iPad's graphics chip works, and the system passes on the right setting |
| App id | `org.orchardlinux.<name>` for apps that ship with the system | `io.github.kovaforge.<name>` | We do not speak for that project |

An app that is to ship inside Omarchy A follows their rules: a design approved first, their components, both processor types, and their repository.

## 14. Testing

| No. | Rule | How we know |
|---|---|---|
| QA1 | **Must** test the core without a screen, in CI, on every change. Include damaged files, missing files, and very long and non-Latin text | Choice |
| QA2 | **Must** start the real window once in CI without a display (`QT_QPA_PLATFORM=offscreen`) and fail on any QML error | Source |
| QA3 | **Should** have a demo mode that needs no camera, network or personal data and can save a picture of the window. It makes review and screenshots easy | Source |
| QA4 | **Must** be used on a real iPad by a person before it is called done, through the whole task and not only the new part. Our QR reader passed every test, and the person holding the iPad still could not join the Wi-Fi | Device |
| QA5 | **Must** be checked upright and on its side, after sleep and wake, after a second tap on its icon, with the keyboard up, and with Qt drawing on the processor | Choice |
| QA6 | **Must** say in the release notes what was not tested | Choice |

**Testing on somebody's iPad**

- Ask first, and look for recent input before you open anything. The person may be holding it.
- A program started over SSH can open behind the home screen. Start it from its icon for a visual check.
- The iPad's SSH server has no SFTP, and no `scp` program either, so `scp` fails with and without `-O`. Pipe the file through `ssh host 'cat > file'` and compare checksums.
- The connection drops when the iPad sleeps. That is not a crash.
- One person installs. Two people who build for the same iPad will overwrite each other.
- Close test copies and remove test files and packages afterwards.

## 15. Repository

| No. | Rule |
|---|---|
| RE1 | **Must** have `README.md`, `docs/SPEC.md` (what it does), `docs/DECISIONS.md` (choices, with evidence) and `docs/CONFORMANCE.md` (the filled in checklist) |
| RE2 | **Must** say in the README what works, what does not, and on which device it was seen |
| RE3 | **Must** keep secrets, device IDs, addresses, network names and personal data out of code, history, pictures and issues |
| RE4 | Changes to somebody else's app **must** be tracked one by one as a proposal and offered back where they help others. We do this in [docs/proposals](https://github.com/KovaForge/omarchy-a/tree/fork/v0.6.4/docs/proposals) |

### Apps inspired by an existing product

| No. | Rule |
|---|---|
| CR1 | **Must** separate the roles. One person writes a functional description from public information. Those who design and build see only that description |
| CR2 | **Must not** take the original apart, or copy its art, icons, layout, text, sounds, presets or name |
| CR3 | **Must** log each source: what, when, and in which role it was read |
| CR4 | **Should** get legal advice on the name, patents and the plan before a public release |

## 16. Not known yet

- How much room the system's edge swipes need on each device.
- Whether Qt reports a minimised window, or one on another workspace, as hidden under labwc.
- Time from the tap on an icon to the first picture, and how long the battery lasts unplugged in one app.
- Delay from a real finger or the Pencil to light on the screen, and from a finger to the sound you hear.
- Whether a higher least speed for the processor makes a game steady at 60 pictures a second, and what that costs in battery.
- Speed after more than seven minutes in use, and in a warm room or a case.
- What an app should do when the on-screen keyboard is already open for something else. It covered the lower quarter of our game.
- Pencil pressure, and when the kernel will support it.
- A package source for our builds, so that system updates never replace them.

## Changes

| Version | Date | What |
|---|---|---|
| 0.1 | 1 January 2027 | First version |
| 0.2 | 1 January 2027 | BU2 names the setting that works, with the check. New: FW7 (crash or success), PA10 (name first) |
| 0.3 | 1 January 2027 | The height of the system bar, in section 1 |
| 0.4 | 1 January 2027 | First figures from the iPad, in section 8. Blood runs on the A10 (FW3, FW7, BU2). New: BU7 (same results on ARM and PC). PF6 asks to redraw only what changed. Section 16 lists what is still open |
| 0.5 | 1 January 2027 | What 3D costs on the A10, and the Chrome setting that works, in section 9 |
| 0.6 | 1 January 2027 | New: PF9 (stay cool during long use), and the window name of a Chrome game |
| 0.7 | 2 January 2027 | Hidden windows, start time, long use and battery, in section 8. PF5 says what Qt reports, PF9 to limit the whole window. Native 3D in section 9 |
| 0.8 | 2 January 2027 | New: GR7 (detail only where people can see it) |
| 0.9 | 2 January 2027 | New: GR8 (draw what stands still once) |

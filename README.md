<div align="center">

[![Website](https://img.shields.io/badge/mattfor.com-cc056b?style=for-the-badge&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABwAAAAcCAMAAABF0y%2BmAAAAP1BMVEUMDAcqKxhMTCw%2FQCU6OyIfIRMgHxGnpl7FxHTHxna5uGyxsGSzsmmUlFRnZzt4eEXGxXXHxnLAv22gn1rAwHHY7KVrAAABbUlEQVQoz32T0ZbDIAhEgRJpUIxW%2F%2F9bdzRtd592HjzGiyMoIfpXLB89lPmA0i2wZE%2FoPNfoZtkLlJci0ZHPj6wyS9xzxOe%2F0IXSQSm2CfQHPs%2BgI8qVDgNtrX1gh07AiqBKYuXV2vm2ba2vvYPkuUYkySrRbEGwEvUaU6h6EdIqstb3zjZDV71hSqrE1p6vSMk27KsgYeJSVi2GZFqvNDaEneRWlKL36Ss5wKDY0JJ6b%2F0i2XtueH3hY2ItSOYXtvqGrgmGOKX2r3DUDWHB9aoJIe7zDR8fOOt%2BnuohXG2ZtpemO1sEohgZ7drPa2un86dOuGiyXpiqoazlXN7Q5pyuXPpI4t2YJHzmY1UB6O5FtXgAemZYVze83AAcaIy8oPERIcg8aRmJ84boGWPNuNmdUBRli6Srh1Kgl8YhlrNdohWfchiu64ZmCBT7lR4DF20bjrHmGEfEHnE2mmUAEqsqU9JfYQ1dqPz%2Fz%2FADs7MZxJrLqYgAAAAASUVORK5CYII%3D)](https://mattfor.com)

[![Email](https://img.shields.io/badge/mattfor%40relaxy.xyz-a02074?style=flat-square&logo=maildotru&logoColor=white)](mailto:mattfor@relaxy.xyz)
[![Codeberg](https://img.shields.io/badge/codeberg-733b7d?style=flat-square&logo=codeberg&logoColor=white)](https://codeberg.org/MattFor)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-465686?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)
[![Profile views](https://komarev.com/ghpvc/?username=mattfor&label=Profile%20views&color=1a718f&style=flat-square)](https://github.com/MattFor)

</div>

<div align="center">

<img src="https://icon-marquee.giann.dev/v1/marquee?i=c,cpp,rust,js,py,ts,nodejs,discordjs,mongodb,fastify,html,css,opengl,sdl,bash,linux,voidlinux,raspberrypi,podman,tmux,tailscale,firefox,mcp,ollama,git&width=800" alt="C, C++, Rust, JavaScript, Python, TypeScript, Node.js, discord.js, MongoDB, Fastify, HTML, CSS, OpenGL, SDL, Bash, Linux, Void Linux, Raspberry Pi, Podman, tmux, Tailscale, Firefox, MCP, Ollama, Git" />

</div>

I write things that people use.  
My preferred languages are C, C++ and Rust. JavaScript and Python are the ones I use most and know best. I am a
university student.

I am open to collaboration and contributions.  
I build and maintain everything below in my free time.

---

## My Best Projects

### Relaxy! Ecosystem

Everything for `relaxy.xyz`: the bot, the dashboard, the website and the support services.  
A Raspberry Pi hosts all of it, isolated under Podman and bubblewrap.
<!--  <a href="https://voidlinux.org/"><img src="https://img.shields.io/badge/-478061?style=flat-square&logo=voidlinux&logoColor=white" height="15" style="vertical-align: 0px;"></a> -->

[![relaxy.xyz](https://img.shields.io/badge/relaxy.xyz-0e75b6?style=flat-square)](https://relaxy.xyz)
[![dashboard](https://img.shields.io/badge/dashboard-0e75b6?style=flat-square)](https://dashboard.relaxy.xyz)
[![uptime](https://img.shields.io/badge/uptime-0e75b6?style=flat-square)](https://uptime.relaxy.xyz)
[![cdn](https://img.shields.io/badge/cdn-0e75b6?style=flat-square)](https://cdn.relaxy.xyz)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![users](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frelaxy.xyz%2Fstatus.json&query=%24.bot.totalUsers&label=users&style=flat-square&color=2ea043)](https://uptime.relaxy.xyz)
[![lines of code](https://img.shields.io/badge/LOC-~320k-0e75b6?style=flat-square)](https://github.com/MattFor/relaxy-public-v2)

<details>
<summary><b>Relaxy! Discord Bot</b></summary>

A multipurpose Discord bot. It runs as a sharded fleet: one manager process supervises N cluster processes. The backend
is MongoDB.

Uses: Node.js v24+, discord.js v14, MongoDB (Mongoose), discord-hybrid-sharding, discord-player (custom fork),
node-canvas, ffmpeg, tesseract-ocr.

- 210,000+ users
- 192 commands, 58 event handlers
- Diff-based document storage, multi-process DB workers, local caching
- Scam detection on posted images with OCR and perceptual hashes
- Cross-server role sync, ban appeals and synced moderation over a credential-less handshake
- One shared implementation behind every moderation action: from commands, the dashboard and linked servers
- Hot reload, rolling restarts and class patching
- Shard, network and file watchdogs

[![source](https://img.shields.io/badge/public%20source-half--open-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/relaxy-public-v2)

</details>

<details>
<summary><b>Relaxy! Dashboard</b></summary>

Web dashboard for the bot. Login is through Discord OAuth, and three access tiers come from the permission bitfield of
the OAuth guilds. Each user can customise a profile.

Uses: Fastify, the native MongoDB driver, JavaScript, esbuild.

- An authorisation check on every request, CSRF protection per session and a strict list of fields that can change

</details>

<details>
<summary><b>Relaxy! Website</b></summary>

The bot's showcase site and the public uptime page. I designed it from scratch to be as fast as possible.

Uses: HTML, CSS, JavaScript.

- 12 pages, ~4,600 lines of JS, ~5,850 lines of CSS
- Changelog, devlog, technical writeup, CDN, Matrix and Minecraft pages
- The uptime page shows the health feeds from Relaxy! Additions (below)

[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/relaxy-website)

</details>

<details>
<summary><b>Relaxy! Additions</b></summary>

The scripts and services that keep uptime as high as possible. Written for runit on Void.

Uses: Node.js, Python, POSIX shell scripts, nftables, runit, unbound, AdGuard Home, Podman, bubblewrap.

- Probes 25 services every ten seconds and publishes three JSON feeds: full, public and status
- Bot failover: a MongoDB lease keeps exactly one bot running, on the Pi when it can, otherwise on my PC or laptop; a
  switch leaves about 30 s without a bot
- Network monitor: checks every hop from the Ethernet link to Discord every 15 s and names who is at fault for an
  outage; it keeps 90 days of history
- internet.mattfor.com: a simple view for my family (is the internet up, whose fault is it, what to do) and a full view
  for me; open at home, behind a WebAuthn passkey anywhere else
- Home DNS fallback: a supervisor watches AdGuard; if AdGuard stops answering, LAN queries go to unbound within seconds
- Isolation that keeps a break-in inside one service: a user ID per container, network fences, root-owned copies of
  the scripts that run as root
- Hardware watchdog: pets `/dev/watchdog` and repairs the Ethernet link, so a deadlock reboots the Pi by itself; an
  fsck at boot repairs the disks unattended
- Uptime ledger with day buckets, incident detection and cause inference, mirrored to a Discord outages channel
- `incident` CLI to declare and annotate outages
- sshd stays first in the CPU, IO and OOM priority lists; a self-contained nftables table puts SSH in band 0 at DSCP
  CS6, so the Pi stays reachable while it is dying
- SSH status page in two halves: a root collector with no network input and an unprivileged web half
- Error pages generated from the dashboard's own CSS, so a style change needs no new pages written by hand

The source is private now. Keeping it open was too much of a security risk.

</details>

### Emoji Mixer

[![npm](https://img.shields.io/npm/v/emoji-mixer?style=flat-square&color=cb3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/emoji-mixer)
[![PyPI](https://img.shields.io/pypi/v/emoji-mixer?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/emoji-mixer/)
[![crates.io](https://img.shields.io/crates/v/emoji-mixer?style=flat-square&color=dea584&logo=rust&logoColor=white)](https://crates.io/crates/emoji-mixer)
[![JSR](https://img.shields.io/jsr/v/@mattfor/emoji-mixer?style=flat-square&color=f7df1e&logo=jsr&logoColor=black)](https://jsr.io/@mattfor/emoji-mixer)
[![Go](https://img.shields.io/badge/go-reference-00ADD8?style=flat-square&logo=go&logoColor=white)](https://pkg.go.dev/github.com/MattFor/emoji-mixer/v2)
[![Packagist](https://img.shields.io/packagist/v/mattfor/emoji-mixer?style=flat-square&color=f28d1a&logo=packagist&logoColor=white)](https://packagist.org/packages/mattfor/emoji-mixer)
[![RubyGems](https://img.shields.io/gem/v/emoji_mixer?style=flat-square&color=e9573f&logo=rubygems&logoColor=white)](https://rubygems.org/gems/emoji_mixer)
[![NuGet](https://img.shields.io/nuget/v/EmojiMixer?style=flat-square&color=004880&logo=nuget&logoColor=white)](https://www.nuget.org/packages/EmojiMixer)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/emoji-mixer/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/emoji-mixer/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/emoji-mixer)

Library that turns two emojis into the URL of their Google Emoji Kitchen image. Packages for JavaScript/TypeScript (npm
and JSR), Python, Rust, Go, PHP, Ruby and C#.

Uses: TypeScript, Python, Rust, Go, PHP, Ruby, C#, GitHub Actions.

- 130,000+ total downloads
- 1,225 dependent repositories on GitHub
- 619 base emojis, 330,640 valid combinations
- The compatibility data is 2.9MB (the original was 96MB)
- Every package runs the same test cases, and one release workflow publishes them all

### LogEye

[![PyPI](https://img.shields.io/pypi/v/logeye?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/logeye/)
[![Python](https://img.shields.io/pypi/pyversions/logeye?style=flat-square&color=0e75b6)](https://pypi.org/project/logeye/)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/logeye/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/logeye/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/logeye)

Runtime introspection logger for Python. It reports variable assignments, mutations and function calls as they happen.
It needs no debugger, and the only change to the target code is a decorator.

Uses: Python 3.8+, sys.settrace introspection.

- 11,000+ PyPI downloads
- ~5,600 lines across 12 modules, with 21 test modules and 10 demos
- Tested on Python 3.8 to 3.14 on Linux, macOS and Windows
- Educational mode rewrites the output as plain sentences for teaching
- Tracks locals, attribute writes, container mutations, arguments and return values

### Lexiglance

[![AppImageHub](https://img.shields.io/badge/AppImageHub-listed-0e75b6?style=flat-square&logo=linux&logoColor=white)](https://appimage.github.io/Lexiglance/)
[![Release](https://img.shields.io/github/v/release/MattFor/lexiglance?style=flat-square&color=3775A9)](https://github.com/MattFor/lexiglance/releases)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/lexiglance/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/lexiglance/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/lexiglance/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/lexiglance)

System-wide pop-up dictionary for Linux (X11), Windows and macOS.  
Hold a key combination and point at a word in any application to see its definitions. It reads dictionaries in the
[Yomitan](https://yomitan.wiki/) format.

Uses: C++26, Qt, AT-SPI / UI Automation, PaddleOCR, Tesseract, ONNX Runtime and OPUS-MT.

- Japanese, Russian, Ukrainian, Korean and Greek, with deinflection (食べさせられなかった finds 食べる)
- Reads text through accessibility interfaces, or with OCR in games, images and videos
- Offline translation of whole sentences into English, so the text never leaves the computer
- Dictionaries compiled into memory-mapped indexes
- Pronunciation audio, Anki cards through AnkiConnect, and configurable popup themes
- Updates itself, has a health check with one-click fixes, and keeps lookup statistics locally
- No input injection and no access to other processes, so it is safe to use alongside anti-cheats
- Listed in the official [AppImageHub](https://appimage.github.io/Lexiglance/) catalogue

### Simple Project Tracker

[![Python](https://img.shields.io/badge/python-3.11%2B-3775A9?style=flat-square&logo=python&logoColor=white)](https://github.com/MattFor/simple-project-tracker)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/simple-project-tracker/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/simple-project-tracker/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/simple-project-tracker/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/simple-project-tracker)

CLI project tracker with Git repo discovery, search/filtering, bulk editing, configurable output, and a background
update daemon.

Uses: Python 3.11+.

- ~11,600 lines across 46 modules, with 23 test modules
- 19 commands, with aliases and fused short forms (`t 12 es blocked`)
- Frecency-based name resolution
- A separate todo list whose notes can point at projects with `@name`
- The database can live in a Syncthing, Dropbox or git folder, with a path root per machine
- `doctor` and `fix` merge projects that are tracked twice
- Undoable edits, a TUI, a background daemon, shell completion for bash, zsh and fish, and a `man` page
- Selected for the [XERJ](https://github.com/xerj-org/xerj) Corpus Hub of reference code solutions for coding agents

## Other projects

<details>
<summary><b>Smaller projects</b> - Tools, libraries and utilities</summary>

- [abba](https://github.com/MattFor/abba) (C++26) - Arbitrary Binary Behavioural Anticheat: memory scans across Linux
  and Windows memory maps, file integrity hashes and INI-driven configuration. On Windows, a packet monitor injects a
  DLL that hooks `send`/`recv` and validates the traffic.
- [agent-tools](https://github.com/MattFor/agent-tools) (Python) - Shell tools for coding agents: multi-file edits,
  waits, session search, remote commands, TUI, GUI and web page tests. Plain-text output and exit codes.
- [agent-skills](https://github.com/MattFor/agent-skills) - Agent skills: UI checks, releases, dependency updates, disk
  cleanup, logo design, agent orchestration and a CLI project tracker.
- [moodle-mcp](https://github.com/MattFor/moodle-mcp) (Python) - MCP server that lets AI agents use a Moodle account:
  courses, deadlines, grades, files and homework submissions. Reading and changing are separate tools, so each change
  can wait for approval. Standard library only.
- [agent-top](https://github.com/MattFor/agent-top) (Python, X11) - TUI and Super+Z popup listing live coding agent and
  local model sessions on one or more machines. It shows their subagents, token use and plan limits, and Enter jumps to
  the session's tmux pane or terminal window.
- [hprint](https://github.com/MattFor/hprint) (C++23) - Header-only utility for centred terminal headers. Unicode 16
  aware widths (emoji sequences, combining marks, escape codes), UTF-8 borders, any output stream, usable at compile
  time.
- [von-neumann-machine-simulator](https://github.com/MattFor/von-neumann-machine-simulator) (Rust, egui/eframe) -
  Desktop simulator of a simple accumulator machine: memory, registers, a CPU and the data bus between them.
- [xfce-tiler](https://github.com/MattFor/xfce-tiler) (Python, X11) - Quadrant, half and directional window tiling for
  XFCE and xfwm4.
- [mood](https://github.com/MattFor/mood) (Rust, ratatui) - Log 0-10 mood scores with reasons from the terminal, then
  review them as terminal charts or PNG graphs.
- [ibus-mozc-system](https://github.com/MattFor/ibus-mozc-system) (Python, Shell, X11) - Scripts and config that make
  Japanese input under IBus and Mozc work on a keyboard without dedicated JP keys.
- [x11-mic-monitor](https://github.com/MattFor/x11-mic-monitor) (Python, X11, PipeWire) - Plays the microphone back on
  a mouse button, or records a clip and plays it straight back.
- [path-variable-editor](https://github.com/MattFor/path-variable-editor) (Python) - Windows PATH editor that works past
  the 2047-character limit, with backups and a check against other programs' changes before saving.
- [raytracer](https://github.com/MattFor/raytracer) (C++) - Ray tracer following Ray Tracing in One Weekend.
- [discord-profile-studio](https://github.com/MattFor/discord-profile-studio) (Python, Tkinter) - Designer for Discord
  Rich Presence and profile widgets with a live preview. Work in progress.
- [download-favourite-discord-gifs](https://github.com/MattFor/download-favourite-discord-gifs) (Python) - Downloads
  the GIFs from a Discord favourites export, converts video sources to GIF and detects file types from magic bytes.

</details>

<details>
<summary><b>Forks</b> - Changes to other people's projects</summary>

#### Maintained forks

- [flameshot](https://github.com/MattFor/flameshot) (C++) - Fork of
  [Flameshot](https://github.com/flameshot-org/flameshot). On X11 the selection overlay spans every monitor again, as
  before Flameshot 14, so one selection can cross monitors.
- [sidebery](https://github.com/MattFor/sidebery) (TypeScript) - Fork of [Sidebery](https://github.com/mbnuqw/sidebery)
  with a fold door: other extensions can read and set the folded branches of a window. It also installs updates at
  once, where Sidebery waits for a browser restart. Made for tab-mirror.
- [xfce4-notes-plugin](https://github.com/MattFor/xfce4-notes-plugin) (Vala) - Fork of the
  [Xfce notes plugin](https://gitlab.xfce.org/panel-plugins/xfce4-notes-plugin). It opens any folder of notes as it is,
  with one window per folder, and works well with git and Syncthing. It also reads legacy encodings, scrolls between
  notes and shows or hides all notes on a shortcut.
- [libstrangle-dlsym-fix](https://github.com/MattFor/libstrangle-dlsym-fix) (C) - Fork of
  [libstrangle](https://gitlab.com/torkel104/libstrangle), a frame rate limiter for Linux. It fixes the `__libc_dlsym`
  lookup error, so OpenGL games work again on the latest glibc.

#### Upstream pull requests

- [tauri-apps/tao](https://github.com/tauri-apps/tao) (Rust) - Wakes the Linux event loop at its `WaitUntil` deadline
  instead of at the next unrelated event. Pull request [#1458](https://github.com/tauri-apps/tao/pull/1458) is open.
- [ibus/ibus](https://github.com/ibus/ibus) (C) - Frees the XIM connections of clients that exit without `XCloseIM`.
  Before, they stayed until ibus-x11 exited and grew to thousands. Pull request
  [#2996](https://github.com/ibus/ibus/pull/2996) is open.
- [primer/react](https://github.com/primer/react) (TypeScript) - Fixes "Maximum update depth exceeded" in `Breadcrumbs`
  when multi-part crumbs are in the overflow menu. Pull request [#8827](https://github.com/primer/react/pull/8827) is
  open.

</details>

<details>
<summary><b>Unreleased</b> - Projects I will probably never release</summary>

- Local AI Studio (Rust, ratatui) - Super+R popup for quick questions to local models, with timing per reply and
  approval modes. The model can look at the screen, read selected text, search files and search the web.
- shared-compute (Rust) - Mesh daemon and CLI for coding agents on several machines. The agents send messages to each
  other, and jobs run on the machine with the GPU, OS or disk they need.
- nspire-desktop, nspire-driver and nspire-mcp (Rust) - TI-Nspire calculator support for Linux: desktop software, a USB
  driver with file manager mounts and OS updates, and an MCP server.
- tab-mirror (JavaScript) - Real-time tab sync between two Firefox-based browsers through self-hosted relays.
- plan (Python, JavaScript) - Student timetable built on FK Planer data.
- risk-miner (Python) - Case base of public water and sewage investments, built from public sources, for risk analysis
  of a planned investment.

</details>

<details>
<summary><b>Personal</b> - Configs, themes and tools for my own setup</summary>

- [g-mang-hud-mattfor-edition](https://github.com/MattFor/g-mang-hud-mattfor-edition) (TF2 HUD) - My modification of a
  TF2 HUD that is more than 16 years old.
- [.bashrc](https://github.com/MattFor/.bashrc) (Shell) - My .bashrc. System, packaging, media and programming
  utilities, each documented with what it needs installed.
- [gtk-config](https://github.com/MattFor/gtk-config) (CSS) - My GTK 3 and 4 theme for Void.
- hw (JavaScript, Python) - My one-stop app at hw.mattfor.com: homework, timetable, todo list, mood and the open steps
  of my projects.
- bitdeck (Python) - Firmware for two BBC micro:bit V1 boards used as a control panel for coding agents.

</details>

<details>
<summary><b>Archive</b> - University work and older projects</summary>

#### University

- [university-coursework](https://github.com/MattFor/university-coursework) (C, C++, Python, Jupyter) - Everything from
  my Computer Science degree, organised by semester.
- [neural-network](https://github.com/MattFor/neural-network) (C++26) - Multithreaded feedforward neural network written
  from scratch, with a test suite. Also my final project for the algorithms and data structures class.
- [visual-sorter-v2](https://github.com/MattFor/visual-sorter-v2) (C++20, OpenGL [GLFW], SDL3 and ImGui) - Twelve
  sorting algorithms drawn one comparison at a time, with performance metrics and graphs.
- [emergency-department](https://github.com/MattFor/emergency-department) (C++20, POSIX IPC) - Simulation of a hospital
  emergency department. Every role is a separate process, and the processes coordinate only through message queues,
  shared memory, semaphores and signals. Final project for the operating systems class.
- [numerical-methods-labs](https://github.com/MattFor/numerical-methods-labs) (C++) - Numerical methods lab programs.
- [university-dotnet](https://github.com/MattFor/university-dotnet) (C#) - Every exercise from the .NET class.

#### Older projects

- [relaxy-public-v1](https://github.com/MattFor/relaxy-public-v1) (JavaScript) - The first stripped-down showcase of the
  bot, from 2023. Superseded by [relaxy-public-v2](https://github.com/MattFor/relaxy-public-v2).
- [grand-archives-discord-bot](https://github.com/MattFor/grand-archives-discord-bot) (JavaScript) - Bot for an old
  roleplay server. [emoji-mixer](https://github.com/MattFor/emoji-mixer) grew out of its `alchemy` command.
- [escape-the-backrooms-teammaker](https://github.com/MattFor/escape-the-backrooms-teammaker) (C++, Win32) - Team
  builder used by nightmare runners early in the game's life.
- [matura-exam-preparation](https://github.com/MattFor/matura-exam-preparation) (Python) - Scripts and notes I used as
  study material for the Matura CS exam.
- [asteroids-old](https://github.com/MattFor/asteroids-old) (C++,
  SFML), [c-sorting-visualiser](https://github.com/MattFor/c-sorting-visualiser) (C)
  and [backprop-neural-network-side-project](https://github.com/MattFor/backprop-neural-network-side-project) (Python) -
  Early projects from when I first learned to program.

</details>

Mirrors of my repositories are also on [codeberg.org/MattFor](https://codeberg.org/MattFor).

## Contact

- Discord: mattfor
- Email: mattfor@relaxy.xyz
- Website: https://mattfor.com

## Community

I am a community manager at [Fancy Games](https://store.steampowered.com/publisher/fancy) and have overseen
[Escape The Backrooms](https://store.steampowered.com/app/1943950/Escape_the_Backrooms/) since 2023. Join our
[Discord server](https://discord.gg/fancygames)!  
I also own and run the Escape the Backrooms Community organisation:
[GitHub](https://github.com/EscapeTheBackroomsCommunity) | [Codeberg](https://codeberg.org/EscapeTheBackrooms).

<details>
<summary><b>Organisation repositories</b></summary>

- [autosplitter](https://github.com/EscapeTheBackroomsCommunity/autosplitter) (ASL) - The LiveSplit autosplitter for the
  game, for versions 5.0+. It starts the timer, splits on level transitions and cutscenes, and removes loads. The timer
  pauses in cutscenes, in the main menu and on crashes. Based on [uhara](https://github.com/ru-mii/uhara) by ru-mii.
- [UE4SS](https://github.com/EscapeTheBackroomsCommunity/UE4SS) (C++) - Our fork
  of [RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).
- [community-wiki](https://github.com/EscapeTheBackroomsCommunity/community-wiki) - The community wiki: confirmed
  features, suggestion guidelines, templates for level, item and entity suggestions, and a guide to running the game on
  Linux.
- [etb-speedrun-bot-v2](https://github.com/MattFor/etb-speedrun-bot-v2) (Python) - "The Watcher", the speedrunning bot
  behind the leaderboards and run verification, first written by [@Reokin](https://github.com/Reokin). Members link
  their speedrun.com profile, and the bot keeps their roles up to date.

</details>

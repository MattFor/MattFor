<div align="center">

[![Website](https://img.shields.io/badge/mattfor.com-cc056b?style=for-the-badge&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABwAAAAcCAMAAABF0y%2BmAAAAP1BMVEUMDAcqKxhMTCw%2FQCU6OyIfIRMgHxGnpl7FxHTHxna5uGyxsGSzsmmUlFRnZzt4eEXGxXXHxnLAv22gn1rAwHHY7KVrAAABbUlEQVQoz32T0ZbDIAhEgRJpUIxW%2F%2F9bdzRtd592HjzGiyMoIfpXLB89lPmA0i2wZE%2FoPNfoZtkLlJci0ZHPj6wyS9xzxOe%2F0IXSQSm2CfQHPs%2BgI8qVDgNtrX1gh07AiqBKYuXV2vm2ba2vvYPkuUYkySrRbEGwEvUaU6h6EdIqstb3zjZDV71hSqrE1p6vSMk27KsgYeJSVi2GZFqvNDaEneRWlKL36Ss5wKDY0JJ6b%2F0i2XtueH3hY2ItSOYXtvqGrgmGOKX2r3DUDWHB9aoJIe7zDR8fOOt%2BnuohXG2ZtpemO1sEohgZ7drPa2un86dOuGiyXpiqoazlXN7Q5pyuXPpI4t2YJHzmY1UB6O5FtXgAemZYVze83AAcaIy8oPERIcg8aRmJ84boGWPNuNmdUBRli6Srh1Kgl8YhlrNdohWfchiu64ZmCBT7lR4DF20bjrHmGEfEHnE2mmUAEqsqU9JfYQ1dqPz%2Fz%2FADs7MZxJrLqYgAAAAASUVORK5CYII%3D)](https://mattfor.com)

[![Email](https://img.shields.io/badge/mattfor%40relaxy.xyz-a02074?style=flat-square&logo=maildotru&logoColor=white)](mailto:mattfor@relaxy.xyz)
[![Codeberg](https://img.shields.io/badge/codeberg-733b7d?style=flat-square&logo=codeberg&logoColor=white)](https://codeberg.org/MattFor)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-465686?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)
[![Profile views](https://komarev.com/ghpvc/?username=mattfor&label=Profile%20views&color=1a718f&style=flat-square)](https://github.com/MattFor)

</div>

<div align="center">

<img src="https://icon-marquee.giann.dev/v1/marquee?i=c,cpp,rust,py,js,ts,lua,java,csharp,bash,nodejs,bun,discordjs,mongodb,fastify,websocket,html,css,qtwidgets,cmake,opengl,sdl,micropython,unity,ghidra,steam,android,linux,voidlinux,hyprland,windows,apple,raspberrypi,podman,caddy,tmux,tailscale,firefox,mcp,ollama,githubactions,git&width=800" alt="C, C++, Rust, Python, JavaScript, TypeScript, Lua, Java, C#, Bash, Node.js, Bun, discord.js, MongoDB, Fastify, WebSocket, HTML, CSS, Qt, CMake, OpenGL, SDL, MicroPython, Unity, Ghidra, Steam, Android, Linux, Void Linux, Hyprland, Windows, macOS, Raspberry Pi, Podman, Caddy, tmux, Tailscale, Firefox, MCP, Ollama, GitHub Actions, Git" />

</div>

I make things that people use.  
Preferred languages: C, C++ and Rust. Most used and best known: JavaScript and Python. Computer Science university
student.

Open to collaboration and contributions.  
All projects below are free-time work.

---

## Main Projects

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

A multipurpose Discord bot. It runs as a sharded fleet: one manager process supervises N cluster processes.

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

The bot's showcase site and the public uptime page, built from scratch for speed.

<img src="https://raw.githubusercontent.com/MattFor/relaxy-website/master/docs/images/showcase.png" alt="Four views of relaxy.xyz: the landing page with live user and server counts, the features, the command list with the help of one command open, and the status page with sample data" width="800">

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
- Bot failover: a MongoDB lease keeps exactly one bot running, on the Pi when it can, otherwise on a PC or laptop; a
  switch leaves about 30 s without a bot
- Network monitor: checks every hop from the Ethernet link to Discord every 15 s and names who is at fault for an
  outage; it keeps 90 days of history
- internet.mattfor.com: a simple view for the household (is the internet up, whose fault is it, what to do) and a full
  view for the administrator; open at home, behind a WebAuthn passkey anywhere else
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

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/emoji-mixer/master/docs/images/showcase.png" alt="A JavaScript and a Python program print Emoji Kitchen URLs, next to twelve mixes, such as an octopus with sunglasses and a crying slice of bread" width="800">

Uses: TypeScript, Python, Rust, Go, PHP, Ruby, C#, GitHub Actions.

- 130,000+ total downloads
- 1,225 dependent repositories on GitHub
- 619 base emojis, 330,640 valid combinations
- The compatibility data is 2.9MB (the original was 96MB)
- Every package runs the same test cases, and one release workflow publishes them all

</details>

### LogEye

[![PyPI](https://img.shields.io/pypi/v/logeye?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/logeye/)
[![Python](https://img.shields.io/pypi/pyversions/logeye?style=flat-square&color=0e75b6)](https://pypi.org/project/logeye/)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/logeye/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/logeye/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/logeye)

Runtime introspection logger for Python. It reports variable assignments, mutations and function calls as they happen.
It needs no debugger, and the only change to the target code is a decorator.

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/logeye/master/docs/images/showcase.png" alt="Four Python scripts with @log and what LogEye prints when they run: an average, a recursive factorial, a shortest path, and changes to an object and a dict" width="800">

Uses: Python 3.8+, sys.settrace introspection.

- 11,000+ PyPI downloads
- ~5,600 lines across 12 modules, with 21 test modules and 10 demos
- Tested on Python 3.8 to 3.14 on Linux, macOS and Windows
- Educational mode rewrites the output as plain sentences for teaching
- Tracks locals, attribute writes, container mutations, arguments and return values

</details>

### Lexiglance

[![AppImageHub](https://img.shields.io/badge/AppImageHub-listed-0e75b6?style=flat-square&logo=linux&logoColor=white)](https://appimage.github.io/Lexiglance/)
[![Release](https://img.shields.io/github/v/release/MattFor/lexiglance?style=flat-square&color=3775A9)](https://github.com/MattFor/lexiglance/releases)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/lexiglance/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/lexiglance/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/lexiglance/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/lexiglance)

System-wide pop-up dictionary for Linux (X11 and Wayland), Windows and macOS.  
Hold a key combination and point at a word in any application to see its definitions. It reads dictionaries in the
[Yomitan](https://yomitan.wiki/) format.

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/lexiglance/master/docs/images/showcase.gif" alt="Lexiglance popups with readings and definitions over a Japanese text, a Russian PDF, a Korean note and a picture, where the sentence is also translated" width="800">

Uses: C++26, Qt, AT-SPI / UI Automation, PaddleOCR, Tesseract, ONNX Runtime and OPUS-MT.

- Japanese, Russian, Ukrainian, Korean and Greek, with deinflection (食べさせられなかった finds 食べる)
- Native Wayland support on Hyprland, GNOME and KDE Plasma
- Reads text through accessibility interfaces, or with OCR in games, images and videos
- Offline translation of whole sentences into English, so the text never leaves the computer
- Dictionaries compiled into memory-mapped indexes
- Pronunciation audio, Anki cards through AnkiConnect, and configurable popup themes
- Updates itself, has a health check with one-click fixes, and keeps lookup statistics locally
- No input injection and no access to other processes, so it is safe to use alongside anti-cheats
- Listed in the official [AppImageHub](https://appimage.github.io/Lexiglance/) catalogue

</details>

### Discord Profile Studio

[![PyPI](https://img.shields.io/pypi/v/discord-profile-studio?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/discord-profile-studio/)
[![Homebrew](https://img.shields.io/badge/homebrew-MattFor%2Ftap-3775A9?style=flat-square&logo=homebrew&logoColor=white)](https://github.com/MattFor/homebrew-tap)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-discord--profile--studio-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/discord-profile-studio)
[![Release](https://img.shields.io/github/v/release/MattFor/discord-profile-studio?style=flat-square&color=3775A9)](https://github.com/MattFor/discord-profile-studio/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/discord-profile-studio/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/discord-profile-studio/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/discord-profile-studio/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/discord-profile-studio)

Discord profiles worth a second look. Design, save and switch whole profiles on Windows, macOS and Linux, with Rich
Presence, widgets, addons and an MCP server. [dps.mattfor.com](https://dps.mattfor.com) has a card to try.

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/discord-profile-studio/master/docs/images/showcase.gif" alt="The studio window: the preview follows each letter typed, shows other favourites under the pointer, updates a widget statistic and changes the profile" width="800">

Uses: Python 3.12+, Tkinter, Typer, Pillow, pystray, MCP.

- A live preview that draws each change as Discord does
- Any number of whole profiles, switched by hand, by the program that runs or by the time of day
- Several presences at once, within the limits of Discord
- An open addon system: programs, scripts and browser extensions show cards of their own
- `dps` in a terminal and `dps mcp` for AI agents do what the window does
- CustomRP presets open as they are
- 63 languages, taken from the system at the first start
- Installers for Windows, macOS and Linux, and portable archives that keep everything in their own folder

</details>

### Simple Project Tracker

[![PyPI](https://img.shields.io/pypi/v/simple-project-tracker?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/simple-project-tracker/)
[![Scoop](https://img.shields.io/scoop/v/simple-project-tracker?bucket=https%3A%2F%2Fgithub.com%2FMattFor%2Fscoop-bucket&style=flat-square&label=scoop&color=3775A9)](https://github.com/MattFor/scoop-bucket)
[![Homebrew](https://img.shields.io/badge/homebrew-MattFor%2Ftap-3775A9?style=flat-square&logo=homebrew&logoColor=white)](https://github.com/MattFor/homebrew-tap)
[![Release](https://img.shields.io/github/v/release/MattFor/simple-project-tracker?style=flat-square&color=3775A9&label=release)](https://github.com/MattFor/simple-project-tracker/releases/latest)
[![Python](https://img.shields.io/badge/python-3.11%2B-3775A9?style=flat-square&logo=python&logoColor=white)](https://github.com/MattFor/simple-project-tracker)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/simple-project-tracker/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/simple-project-tracker/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/simple-project-tracker/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/simple-project-tracker)

CLI project tracker with Git repo discovery, search/filtering, bulk editing, configurable output, and a background
update daemon.

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/simple-project-tracker/master/docs/images/showcase.png" alt="Four views of the tracker on eight sample projects: the browser grouped by folder, t ls with coloured statuses and notes, t check with the size, language and git state of one project, and the todo list with the totals" width="800">

Uses: Python 3.11+.

- ~11,600 lines across 46 modules, with 23 test modules
- 19 commands, with aliases and fused short forms (`t 12 es blocked`)
- Frecency-based name resolution
- A separate todo list whose notes can point at projects with `@name`
- The database can live in a Syncthing, Dropbox or git folder, with a path root per machine
- `doctor` and `fix` merge projects that are tracked twice
- Undoable edits, a TUI, a background daemon, shell completion for bash, zsh and fish, and a `man` page
- Selected for the [XERJ](https://github.com/xerj-org/xerj) Corpus Hub of reference code solutions for coding agents

</details>

### Shared Compute

[![crates.io](https://img.shields.io/crates/v/shared-compute?style=flat-square&color=dea584&logo=rust&logoColor=white)](https://crates.io/crates/shared-compute)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-shared--compute-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/shared-compute)
[![Release](https://img.shields.io/github/v/release/MattFor/shared-compute?style=flat-square&color=3775A9)](https://github.com/MattFor/shared-compute/releases)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/shared-compute/blob/master/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/MattFor/shared-compute/ci.yml?style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/MattFor/shared-compute/actions/workflows/ci.yml)
[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/shared-compute)

Mesh daemon and CLI for coding agents on several machines. The agents send messages to each other, and each job runs
on the machine with the GPU, OS, VM, tools or free disk it needs.

<details>
<summary><b>Details</b></summary>

<img src="https://raw.githubusercontent.com/MattFor/shared-compute/master/docs/images/cli-session.png" alt="shared-compute on three scratch nodes: the agent sessions on desktop, laptop and server with where a cargo job fits, the tests run on laptop, a message that the session on server reads, and a file stashed on server and brought back" width="800">

Uses: Rust, Tokio, Noise, RustCrypto (ML-KEM, ML-DSA, Ed448, X448), SPAKE2, mDNS, MCP.

- ~80,700 lines of Rust in 16 crates, with 760+ tests
- 36 CLI commands and 23 MCP tools
- Works with Claude Code, Codex, Copilot, Cursor, Antigravity and Vibe
- Runs on Linux, macOS, Windows and Android; CI tests the first three, and every release ships binaries for 5 targets
- Pure Rust with `unsafe` forbidden and no C code, so the Linux releases are static musl binaries
- No central server: machines link over ssh, a private network or the LAN
- Signed and encrypted end to end with post-quantum hybrid keys (ML-DSA-87 + Ed448, ML-KEM-1024 + X448)
- A job on another machine keeps running when the daemon that asked for it restarts or crashes; no output is lost or
  shown twice
- Invite codes let a teammate's machines join a group, and their jobs run in bubblewrap or Podman
- In daily use on four machines: a desktop PC, a laptop, a Raspberry Pi and an Android phone

</details>

### TI-Nspire Ecosystem

Open-source software for TI-Nspire calculators on Linux: a driver, a desktop app like TI's Student Software, and MCP
servers that let AI agents use a calculator. The driver covers every TI-Nspire with a USB link, from the Clickpad to the
CX II family; hardware tests so far are on a CX II-T CAS.

[![nspire-cli](https://img.shields.io/crates/v/nspire-cli?style=flat-square&color=dea584&logo=rust&logoColor=white&label=nspire-cli)](https://crates.io/crates/nspire-cli)
[![nspire-mcp](https://img.shields.io/crates/v/nspire-mcp?style=flat-square&color=dea584&logo=rust&logoColor=white&label=nspire-mcp)](https://crates.io/crates/nspire-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-nspire--mcp-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/nspire-mcp)
[![nspire-desktop](https://img.shields.io/github/v/release/MattFor/nspire-desktop?style=flat-square&color=3775A9&label=nspire-desktop)](https://github.com/MattFor/nspire-desktop/releases)
[![nspire-compute](https://img.shields.io/github/v/release/MattFor/nspire-compute?style=flat-square&color=3775A9&label=nspire-compute)](https://github.com/MattFor/nspire-compute/releases)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-nspire--compute-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/nspire-compute)
[![License](https://img.shields.io/badge/license-MIT-0e75b6?style=flat-square)](https://github.com/MattFor/nspire-desktop/blob/master/LICENSE)

<details>
<summary><b>Nspire Desktop</b></summary>

Desktop software for TI-Nspire calculators, modelled on TI-Nspire Student Software.

<img src="https://raw.githubusercontent.com/MattFor/nspire-desktop/master/docs/images/calculator.png" alt="A Calculator page with fractions, a solve, a definite integral, matrices and a limit in 2D, next to the Math Templates palette" width="640">

Uses: Rust, GTK 4, Giac, MicroPython, Lua 5.1.

- Calculator, Notes, Graphs, Geometry, Lists & Spreadsheet, Data & Statistics and Program Editor pages with TI's menus
  and dialogs; Giac computes the results and TI's forms show them
- Python pages in a sandboxed MicroPython, Lua pages and widgets in a confined Lua 5.1
- Content Explorer for the computer and connected handhelds, screen capture, and OS installation with checks before
  anything is sent
- Lossless saving: unedited parts of a document are written back byte for byte
- Covers about 74% of the menu items of TI-Nspire CX CAS Student Software 6.3
- Ships as a Flatpak, .deb, .rpm, .apk and Arch package, for x86_64 and aarch64

[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/nspire-desktop)

</details>

<details>
<summary><b>Nspire Driver</b></summary>

Plug-and-play Linux support for TI-Nspire calculators.

<img src="https://raw.githubusercontent.com/MattFor/nspire-driver/master/docs/images/cli-session.png" alt="A terminal running nspire devices, nspire tree and nspire info against a simulated TI-Nspire CX II CAS" width="640">

Uses: Rust, FUSE, nusb, zbus.

- A calculator mounts as a drive in the file manager when plugged in, with a notification
- One daemon owns the USB link, so the file manager, the CLI and other programs share the calculator
- The `nspire` CLI: files, document previews, screenshots, key presses, backups, OS installs and updates, JSON output
- Plain `.py`, `.txt` and `.lua` files become Python, Notes and Lua documents
- A bridge lets TI's own Windows software, running under Wine, reach the calculator
- 8 crates on crates.io

[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/nspire-driver)

</details>

<details>
<summary><b>Nspire MCP</b></summary>

MCP server that lets AI agents use a TI-Nspire calculator.

<img src="https://raw.githubusercontent.com/MattFor/nspire-mcp/master/docs/images/python-editor.png" alt="A TI-Nspire CX II-T CAS showing readme_plot.py in its Python editor, a program an agent wrote through nspire-mcp" width="640">

Uses: Rust, rmcp, Tokio.

- Files on the calculator: list, download, upload, rename, copy and delete
- Documents read page by page: Notes, Python, Lua and TI-Basic source, Calculator history, spreadsheet cells, variables
- Python programs and Notes documents written from plain text
- Screenshots returned as images, plus key presses and typing on the handheld
- No OS installs, no recursive deletes, no overwrites without a flag, and never TI's exam-mode exit file
- On crates.io and the MCP Registry

[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/nspire-mcp)

</details>

<details>
<summary><b>Nspire Compute</b></summary>

TI-Nspire CX CAS answers for agents and scripts: an MCP server and CLI that run Nspire Desktop's engine here or on the
best free shared-compute machine.

<img src="https://raw.githubusercontent.com/MattFor/nspire-compute/master/docs/images/eval.png" alt="Terminal output of nspire-compute eval solving, factoring, differentiating and formatting expressions in TI-Nspire forms" width="640">

Uses: Rust, Giac, rmcp, shared-compute.

- Exact algebra, calculus, equation solving, matrices, statistics and finance, in the handheld's own answer forms
- One MCP tool, `calculate`, with angle mode, calculation mode, display digits and a time limit on every call
- Each expression passes as one argument, never through a shell or as Giac code
- Static Linux binaries for x86_64 and aarch64
- On the MCP Registry

[![source](https://img.shields.io/badge/source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MattFor/nspire-compute)

</details>

## Other projects

<details>
<summary><b>Smaller projects</b> - Tools, libraries and utilities</summary>

- [gif-studio](https://github.com/MattFor/gif-studio) (Python, Tkinter, ffmpeg) - Desktop workbench for seamless
  looping GIFs, Discord profile assets, Steam artwork and animated WebP from local videos or links. It exports whole
  sets at once and shrinks each file until it fits the platform's size limit. Linux, Windows and macOS.
- [abba](https://github.com/MattFor/abba) (C++26) - Arbitrary Binary Behavioural Anticheat: memory scans across Linux
  and Windows memory maps, file integrity hashes and INI-driven configuration. On Windows, a packet monitor injects a
  DLL that hooks `send`/`recv` and validates the traffic.
- [moodle-mcp](https://github.com/MattFor/moodle-mcp)
  [![PyPI](https://img.shields.io/pypi/v/moodle-mcp-server?style=flat-square&color=3775A9&label=pypi)](https://pypi.org/project/moodle-mcp-server/)
  [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-moodle--mcp-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/moodle-mcp)
  (Python) - MCP server that lets AI agents use a Moodle account:
  courses, deadlines, grades, files and homework submissions. Reading and changing are separate tools, so each change
  can wait for approval. Standard library only.
- [vita-desktop](https://github.com/MattFor/vita-desktop)
  [![vita.mattfor.com](https://img.shields.io/badge/vita.mattfor.com-0e75b6?style=flat-square)](https://vita.mattfor.com)
  [![Release](https://img.shields.io/github/v/release/MattFor/vita-desktop?style=flat-square&color=3775A9&label=release)](https://github.com/MattFor/vita-desktop/releases/latest)
  (Rust, egui/eframe, wgpu) - Desktop app for a modded PlayStation Vita on Linux, Windows and macOS. Visual file
  explorer and VPK package installs work over Wi-Fi or USB; screen, sound, controls and FPS mode run over USB. Tested
  on Linux with one real console (PCH-1000, firmware 3.65); Windows 11 and macOS 15 ran only with a simulated one.
- [vita-setup](https://github.com/MattFor/vita-setup)
  [![vita.mattfor.com](https://img.shields.io/badge/vita.mattfor.com-0e75b6?style=flat-square)](https://vita.mattfor.com/set-up/)
  [![Release](https://img.shields.io/github/v/release/MattFor/vita-setup?style=flat-square&color=3775A9&label=release)](https://github.com/MattFor/vita-setup/releases/latest)
  (C, VitaSDK) - PlayStation Vita homebrew app that installs VitaCompanion 1.13 and, by choice, vitastream 2.5 onto
  `ur0:tai`. Verifies files with SHA-256, keeps a dated `config.txt` backup, recovers from power cuts and offers a full
  undo. Tested on one real console (PCH-1000, firmware 3.65) and in Vita3K.
- [vita-driver](https://github.com/MattFor/vita-driver)
  [![vita.mattfor.com](https://img.shields.io/badge/vita.mattfor.com-0e75b6?style=flat-square)](https://vita.mattfor.com)
  [![crates.io](https://img.shields.io/crates/v/vita-driver-cli?style=flat-square&color=dea584&label=crates.io)](https://crates.io/crates/vita-driver-cli)
  (Rust, FUSE) - Drive, command line and daemon for a modded PlayStation Vita, over USB or Wi-Fi. On Linux the console
  shows up as a drive in the file manager. Tested on Linux with one real console over USB (connection, commands,
  silent-port handling) and Wi-Fi (files, input, screenshots and the drive). CLI package installs, CLI app launches,
  macOS 15 and Windows 11 ran only with a simulated one.
- [vita-mcp](https://github.com/MattFor/vita-mcp)
  [![vita.mattfor.com](https://img.shields.io/badge/vita.mattfor.com-0e75b6?style=flat-square)](https://vita.mattfor.com)
  [![crates.io](https://img.shields.io/crates/v/vita-mcp?style=flat-square&color=dea584&label=crates.io)](https://crates.io/crates/vita-mcp)
  [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-vita--mcp-0e75b6?style=flat-square)](https://registry.modelcontextprotocol.io/?q=io.github.MattFor/vita-mcp)
  (Rust) - MCP server that lets AI agents use a PlayStation Vita through vita-driver: deploy homebrew, screenshots,
  input, logs, crash dumps and files. Nine of its 14 tools ran with a real console over Wi-Fi on Linux. The other
  five, USB, macOS and Windows ran only with a simulated one.
- [agent-top](https://github.com/MattFor/agent-top) (Python, X11) - TUI and Super+Z popup listing live coding agent and
  local model sessions on one or more machines. It shows their subagents, token use and plan limits, and Enter jumps to
  the session's tmux pane or terminal window.
- [local-ai-studio](https://github.com/MattFor/local-ai-studio) (Rust, ratatui) - Popup chat for local Ollama models,
  with timing per reply and approval modes. The model can read the screen, the selection and files, and search the web.
  A terminal hub shows the usage and plan limits of the installed coding-agent CLIs.
- [agent-parity](https://github.com/MattFor/agent-parity)
  [![PyPI](https://img.shields.io/pypi/v/agent-parity-cli?style=flat-square&color=3775A9&label=pypi)](https://pypi.org/project/agent-parity-cli/)
  (Python) - Keeps six coding-agent CLIs alike on one or more
  machines: versions, updates, and MCP servers written into each agent's own config format.
- [vmlab](https://github.com/MattFor/vmlab) (Bash, Python, QEMU) - Test VMs for Windows, macOS and seven Linux desktops,
  driven from one CLI by people and coding agents. It syncs a project into a guest, runs its tests, takes screenshots
  and stops idle VMs.
- [clawd](https://github.com/MattFor/clawd) (Python, X11) - Unofficial terminal pet of Claude Code's mascot that acts
  out local coding agents and shared-compute mesh activity: tool calls, approval prompts, turn finishes and remote jobs.
  Standard library only.
- [hprint](https://github.com/MattFor/hprint) (C++23) - Header-only utility for centred terminal headers. Unicode 16
  aware widths (emoji sequences, combining marks, escape codes), UTF-8 borders, any output stream, usable at compile
  time.
- [von-neumann-machine-simulator](https://github.com/MattFor/von-neumann-machine-simulator) (Rust, egui/eframe) -
  Desktop simulator of a simple accumulator machine: memory, registers, a CPU and the data bus between them.
- [xfce-tiler](https://github.com/MattFor/xfce-tiler) (Python, X11) - Quadrant, half and directional window tiling for
  XFCE and xfwm4.
- [xfce-taskbar-sync](https://github.com/MattFor/xfce-taskbar-sync) (Shell, C, X11) - Patches the XFCE panel's Window
  Buttons plugin so a drag-and-drop window order shows on every panel at once, and a window button can move to the
  taskbar of another monitor. Installs into `~/.local` with no root access.
- [ibus-mozc-system](https://github.com/MattFor/ibus-mozc-system) (Python, Shell, X11) - Scripts and config that make
  Japanese input under IBus and Mozc work on a keyboard without dedicated JP keys.
- [x11-mic-monitor](https://github.com/MattFor/x11-mic-monitor) (Python, X11, PipeWire) - Plays the microphone back on
  a mouse button, or records a clip and plays it straight back.
- [path-variable-editor](https://github.com/MattFor/path-variable-editor) (Python) - Windows PATH editor that works past
  the 2047-character limit, with backups and a check against other programs' changes before saving.
- [raytracer](https://github.com/MattFor/raytracer) (C++) - Ray tracer following Ray Tracing in One Weekend.
- [download-favourite-discord-gifs](https://github.com/MattFor/download-favourite-discord-gifs) (Python) - Downloads
  the GIFs from a Discord favourites export, converts video sources to GIF and detects file types from magic bytes.

</details>

<details>
<summary><b>Forks</b> - Changes to other people's projects</summary>

- [flameshot](https://github.com/MattFor/flameshot) (C++) - Fork of
  [Flameshot](https://github.com/flameshot-org/flameshot). On X11 the selection overlay spans every monitor again, as
  before Flameshot 14, so one selection can cross monitors.
- [sidebery](https://github.com/MattFor/sidebery) (TypeScript) - Fork of [Sidebery](https://github.com/mbnuqw/sidebery)
  with a fold door: other extensions can read and set the folded branches of a window. Pinned tabs can be tree parents
  and fold like any other branch. It also installs updates at once, where Sidebery waits for a browser restart. Made
  for tab-mirror.
- [xfce4-notes-plugin](https://github.com/MattFor/xfce4-notes-plugin) (Vala) - Fork of the
  [Xfce notes plugin](https://gitlab.xfce.org/panel-plugins/xfce4-notes-plugin). It opens any folder of notes as it is,
  with one window per folder, and works well with git and Syncthing. It also reads legacy encodings, scrolls between
  notes and shows or hides all notes on a shortcut.
- [libstrangle-dlsym-fix](https://github.com/MattFor/libstrangle-dlsym-fix) (C) - Fork of
  [libstrangle](https://gitlab.com/torkel104/libstrangle), a frame rate limiter for Linux. It fixes the `__libc_dlsym`
  lookup error, so OpenGL games work again on the latest glibc.

</details>

<details>
<summary><b>Contributions</b> - Pull requests and issues in other projects</summary>

Merged pull requests:

- [tauri-apps/tao#1458](https://github.com/tauri-apps/tao/pull/1458) [![state](https://img.shields.io/github/issues/detail/state/tauri-apps/tao/1458?style=flat-square&label=)](https://github.com/tauri-apps/tao/pull/1458) -
  Linux: wake the event loop at the `WaitUntil` deadline.

Open pull requests:

- [ibus/ibus#2996](https://github.com/ibus/ibus/pull/2996) [![state](https://img.shields.io/github/issues/detail/state/ibus/ibus/2996?style=flat-square&label=)](https://github.com/ibus/ibus/pull/2996) -
  IMdkit: free the connections of clients that exit without `XCloseIM`.
- [primer/react#8827](https://github.com/primer/react/pull/8827) [![state](https://img.shields.io/github/issues/detail/state/primer/react/8827?style=flat-square&label=)](https://github.com/primer/react/pull/8827) -
  Breadcrumbs: fix "Maximum update depth exceeded" with multi-part crumbs in the overflow menu.
- [SteamClientHomebrew/ThemeDatabase#25](https://github.com/SteamClientHomebrew/ThemeDatabase/pull/25) [![state](https://img.shields.io/github/issues/detail/state/SteamClientHomebrew/ThemeDatabase/25?style=flat-square&label=)](https://github.com/SteamClientHomebrew/ThemeDatabase/pull/25) -
  Add the Classic VGUI theme.
- [microsoft/winget-pkgs#511841](https://github.com/microsoft/winget-pkgs/pull/511841) [![state](https://img.shields.io/github/issues/detail/state/microsoft/winget-pkgs/511841?style=flat-square&label=)](https://github.com/microsoft/winget-pkgs/pull/511841) -
  New package: Lexiglance 1.6.0.
- [microsoft/winget-pkgs#511908](https://github.com/microsoft/winget-pkgs/pull/511908) [![state](https://img.shields.io/github/issues/detail/state/microsoft/winget-pkgs/511908?style=flat-square&label=)](https://github.com/microsoft/winget-pkgs/pull/511908) -
  New package: Simple Project Tracker 1.5.0.

Issues:

- [ibus/ibus#2995](https://github.com/ibus/ibus/issues/2995) [![state](https://img.shields.io/github/issues/detail/state/ibus/ibus/2995?style=flat-square&label=)](https://github.com/ibus/ibus/issues/2995) -
  ibus-x11 leaks a window and a connection for every XIM client that exits without `XCloseIM()`.
- [primer/react#8790](https://github.com/primer/react/issues/8790) [![state](https://img.shields.io/github/issues/detail/state/primer/react/8790?style=flat-square&label=)](https://github.com/primer/react/issues/8790) -
  Breadcrumbs: "Maximum update depth exceeded" with multi-part crumbs, a regression from #8748.
- [primer/react#8739](https://github.com/primer/react/issues/8739) [![state](https://img.shields.io/github/issues/detail/state/primer/react/8739?style=flat-square&label=)](https://github.com/primer/react/issues/8739) -
  Breadcrumbs: the overflow calculation never ends for one crumb in a very narrow container.
- [SteamClientHomebrew/Millennium#1044](https://github.com/SteamClientHomebrew/Millennium/issues/1044) [![state](https://img.shields.io/github/issues/detail/state/SteamClientHomebrew/Millennium/1044?style=flat-square&label=)](https://github.com/SteamClientHomebrew/Millennium/issues/1044) -
  Load `libmillennium_x64.so` from the bootstrap's own folder, and find OpenSSL under Flatpak Steam.
- [SteamClientHomebrew/Millennium#1043](https://github.com/SteamClientHomebrew/Millennium/issues/1043) [![state](https://img.shields.io/github/issues/detail/state/SteamClientHomebrew/Millennium/1043?style=flat-square&label=)](https://github.com/SteamClientHomebrew/Millennium/issues/1043) -
  The class remapper drops a readable class name that Steam's scripts still write.
- [oven-sh/bun#19719](https://github.com/oven-sh/bun/issues/19719) [![state](https://img.shields.io/github/issues/detail/state/oven-sh/bun/19719?style=flat-square&label=)](https://github.com/oven-sh/bun/issues/19719) -
  Crash with `@napi-rs/canvas-linux-arm64-gnu`.

</details>

<details>
<summary><b>Unreleased</b> - Private projects with no release plan</summary>

- plan (Python, JavaScript) - Student timetable built on FK Planer data.
- risk-miner (Python) - Case base of public water and sewage investments, built from public sources, for risk analysis
  of a planned investment.

</details>

<details>
<summary><b>Games</b> - Mods, themes and old games made playable again</summary>

- [graviteam-tactics-modkit](https://github.com/MattFor/graviteam-tactics-modkit) (C++) - Mod loader, mod API, an
  in-game console and test tools for Graviteam Tactics: Tunisia 1943 and Mius-Front.
- [graviteam-tactics-direct-control](https://github.com/MattFor/graviteam-tactics-direct-control) (C++) - The first
  mod made with the modkit: take any vehicle, gun or soldier and drive, aim and fire it yourself, while the crew AI
  still shifts gears and loads. With real sights, a commander's view, a status panel and first person for soldiers.
- [graviteam-tactics-minimap](https://github.com/MattFor/graviteam-tactics-minimap) (C++) - Shows the battle on a small
  map in a corner of the screen: the ground, your units and the enemies they see.
- [graviteam-tactics-multiplayer](https://github.com/MattFor/graviteam-tactics-multiplayer) (C++) - Lets 2 to 8 players
  fight a battle over the internet, with a server list in the main menu.
- [graviteam-tactics-cheat-menu](https://github.com/MattFor/graviteam-tactics-cheat-menu) (C++) - Endless ammunition, no
  damage, instant loading and repairs, for one unit or the whole side.
- [steam-classic-vgui](https://github.com/MattFor/steam-classic-vgui) (CSS) - Classic VGUI, the green look of old Steam
  on today's Steam client, as a Millennium theme. Based on OldSteam by MapleAtMorning, with its author's permission.
- [mobile-game-revival](https://github.com/MattFor/mobile-game-revival) - Old mobile games made playable again on Linux
  and current Android phones, with a tool for each game:
  - [samurai-vs-zombies](https://github.com/MattFor/samurai-vs-zombies) (Python) - Launcher and save sync
    for the community builds of Samurai vs Zombies Defense 1 and 2.
  - [card-wars](https://github.com/MattFor/card-wars) (Shell) - Launcher for the community port of
    Adventure Time: Card Wars, and a recipe that builds the port for Android.
  - [contract-killer](https://github.com/MattFor/contract-killer) (Shell) - Runs the community PC ports of
    Contract Killer and Contract Killer: Zombies under Wine, offline in a jail.
  - [clumsy-ninja](https://github.com/MattFor/clumsy-ninja) (Python) - Patches your own copy of Clumsy
    Ninja: a touch fix for phones with a camera cutout, 60 or 120 fps, and a save backup.
  - [carmageddon](https://github.com/MattFor/carmageddon) (Shell, C) - Builds Carmageddon and its Splat Pack
    from your own PC copy as one app for 64-bit Android phones.
  - [run-sackboy-run](https://github.com/MattFor/run-sackboy-run) (Shell, C++, Java) - Rebuilds Run Sackboy!
    Run! from your own copy as one app for 64-bit Android phones.
  - [android-game-ports](https://github.com/MattFor/android-game-ports) (Python, Shell, Java) - Rebuilds the mobile
    Carmageddon, Pixel Mall, Sky Gamblers: Rise of Glory and Zombie Farm 2 from your own copy for phones that take only
    64-bit apps.

</details>

<details>
<summary><b>Personal</b> - Configs, themes and tools for a personal setup</summary>

- [g-mang-hud-mattfor-edition](https://github.com/MattFor/g-mang-hud-mattfor-edition) (TF2 HUD) - Modified version of a
  TF2 HUD that is more than 16 years old.
- [.bashrc](https://github.com/MattFor/.bashrc) (Shell) - A .bashrc for Void Linux. System, packaging, media and
  programming utilities, each documented with what it needs installed.
- [gtk-config](https://github.com/MattFor/gtk-config) (CSS) - GTK 3 and 4 theme for Void Linux.
- [agent-tools](https://github.com/MattFor/agent-tools) (Python) - Shell tools for coding agents: multi-file edits,
  waits, session search, remote commands, TUI, GUI and web page tests. Plain-text output and exit codes.
- [agent-skills](https://github.com/MattFor/agent-skills) - Agent skills: UI checks, releases, dependency updates, disk
  cleanup, logo design, agent orchestration and a CLI project tracker.
- [mood](https://github.com/MattFor/mood) (Rust, ratatui) - Log 0-10 mood scores with reasons from the terminal, then
  review them as terminal charts or PNG graphs.
- [tab-mirror](https://github.com/MattFor/tab-mirror) (JavaScript, Python) - Real-time tab sync between two
  Firefox-based browsers through self-hosted relays. With the [Sidebery fork](https://github.com/MattFor/sidebery), the
  tab tree syncs too.
- mattfor-app (JavaScript, Python) - One-stop personal app at hw.mattfor.com: homework, timetable, todo list, mood and
  open project steps.
- [bitdeck](https://github.com/MattFor/microbit) (Python) - Firmware and PC daemon for two BBC micro:bit V1 boards used
  as a desk panel for coding agents. One button accepts the oldest agent prompt, and the display shows every agent and
  its tool calls.

</details>

<details>
<summary><b>Archive</b> - University work and older projects</summary>

#### University

- [university-coursework](https://github.com/MattFor/university-coursework) (C, C++, Python, Jupyter) - All coursework
  from a Computer Science degree, organised by semester.
- [neural-network](https://github.com/MattFor/neural-network) (C++26) - Multithreaded feedforward neural network written
  from scratch, with a test suite. Also the final project for the algorithms and data structures class.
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
- [matura-exam-preparation](https://github.com/MattFor/matura-exam-preparation) (Python) - Scripts and notes used as
  study material for the Matura CS exam.
- [asteroids-old](https://github.com/MattFor/asteroids-old) (C++,
  SFML), [c-sorting-visualiser](https://github.com/MattFor/c-sorting-visualiser) (C)
  and [backprop-neural-network-side-project](https://github.com/MattFor/backprop-neural-network-side-project) (Python) -
  First projects, written while learning to program.

</details>

Mirrors of these repositories are also on [codeberg.org/MattFor](https://codeberg.org/MattFor).

## Contact

- Discord: mattfor
- Email: mattfor@relaxy.xyz
- Website: https://mattfor.com

## Community

Community manager at [Fancy Games](https://store.steampowered.com/publisher/fancy), overseeing
[Escape The Backrooms](https://store.steampowered.com/app/1943950/Escape_the_Backrooms/) since 2023. Join the
[Discord server](https://discord.gg/fancygames)!  
Owner and maintainer of the Escape the Backrooms Community organisation:
[GitHub](https://github.com/EscapeTheBackroomsCommunity) | [Codeberg](https://codeberg.org/EscapeTheBackrooms).

<details>
<summary><b>Organisation repositories</b></summary>

- [autosplitter](https://github.com/EscapeTheBackroomsCommunity/autosplitter) (ASL) - The LiveSplit autosplitter for the
  game, for versions 5.0+. It starts the timer, splits on level transitions and cutscenes, and removes loads. The timer
  pauses in cutscenes, in the main menu and on crashes. Based on [uhara](https://github.com/ru-mii/uhara) by ru-mii.
- [UE4SS](https://github.com/EscapeTheBackroomsCommunity/UE4SS) (C++) - The organisation's fork
  of [RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).
- [community-wiki](https://github.com/EscapeTheBackroomsCommunity/community-wiki) - The community wiki: confirmed
  features, suggestion guidelines, templates for level, item and entity suggestions, and a guide to running the game on
  Linux.
- [etb-speedrun-bot-v2](https://github.com/MattFor/etb-speedrun-bot-v2) (Python) - "The Watcher", the speedrunning bot
  behind the leaderboards and run verification, first written by [@Reokin](https://github.com/Reokin). Members link
  their speedrun.com profile, and the bot keeps their roles up to date.

</details>

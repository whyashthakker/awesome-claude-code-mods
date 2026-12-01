## Community mods

19 independently published mods. Fourteen were checked against author documentation on **October 3, 2026**; the last five (cadence, desktop-blue-marble, desktop-event-horizon, desktop-matrix-rain, desktop-fourfiveone) were listed by their author on **November 30 and December 1, 2026**. Install these from their authors' marketplaces. The descriptions and commands below are documentation reviews; we have not installed, run, or security-audited these projects. The collection's 70 bundled plugins and their test results are separate.

Use Claude Code **2.1.287+**. [Anthropic's current documentation](https://code.claude.com/docs/en/plugins/mods/overview#turn-mods-on-or-off) says mods are enabled by default and the old `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` flag is ignored. Entries marked **early-access documentation** describe older builds; their compatibility with the current API remains unverified. Run `/reload-plugins` after installing into an open session.

| Need | Community mod | Setup or behavior to know |
| --- | --- | --- |
| See which image you pasted | [Claude Image View](https://github.com/jarrodwatts/claude-image-view) | Kitty graphics terminal; macOS or Linux |
| Preview a web app beside your conversation | [terminal-browser](https://github.com/zenbu-labs/terminal-browser/blob/main/claude-code-plugin/README.md) | Browser binary, kitty graphics and Unicode placeholders |
| Follow PR checks and reviews while coding | [cc-pr-tracker](https://github.com/sezaakgun/cc-pr-tracker) | Authenticated GitHub CLI; polls GitHub |
| Read diagrams inside the transcript | [claude-mermaid](https://github.com/galElmalah/claude-mods) | Replaces Mermaid fences with box-art diagrams |
| Keep follow-up prompts in order | [claude-queue](https://github.com/galElmalah/claude-mods/tree/main/claude-queue) | Automatically submits queued text after turns end |
| Make tables, code and charts easier to scan | [prismantis](https://github.com/NahumLitvin/prismantis) | Reply themes, copy controls and optional diagram hints |
| Inspect cost, cache and tool latency together | [cctop](https://github.com/tomstagl/cctop) | Separate cctop binary; some readings are estimates |
| Follow subagents and permission decisions | [Flightdeck](https://github.com/scasella/claude-flightdeck) | Observes session events; does not decide permissions |
| Ask a side question about the current session | [aside](https://github.com/JayDoubleu/aside) | Makes additional model calls with token costs |
| Redact detected sensitive values before model input | [secret-redactor](https://github.com/ray-amjad/awesome-claude-code-function-hooks/tree/main/plugins/secret-redactor) | Reversible, session-memory placeholders; detection has limits |
| Personalize the prompt with reactive artwork | [pixelband](https://github.com/furqan-khan07/pixelband) | Local images/GIFs; some formats need an OS converter |
| Use waiting time for a breathing animation | [Mindful Claude](https://github.com/halluton/Mindful-Claude) | Configurable breathing band while a turn runs |
| Play Doom deathmatch while waiting | [Intermission](https://github.com/jarrodwatts/intermission) | macOS 15+, Ghostty/kitty, game download and shared-server connection |
| Play Doom locally inside a pane | [claude-doom](https://github.com/ChaseWNorton/claude-doom) | Apple Silicon alpha; pinned older Claude runtime and native engine |
| See usage windows and prompt-cache state above the prompt | [cadence](https://github.com/MoebiuS451/cadence) | Estimates from Claude Code's own usage data; optional Windows app behind its Burn button |
| Put the Earth seen from orbit behind the Desktop app | [desktop-blue-marble](https://github.com/MoebiuS451/claude-desktop-blue-marble) | Desktop app with a GPU that plays theme shaders; still map otherwise |
| Put a lensed black hole behind the Desktop app | [desktop-event-horizon](https://github.com/MoebiuS451/claude-desktop-event-horizon) | Desktop app with a GPU that plays theme shaders; still picture otherwise |
| Theme the Desktop app with animated digital rain | [desktop-matrix-rain](https://github.com/MoebiuS451/claude-desktop-matrix-rain) | Desktop app; lighter SVG rain under Reduce Motion or on a weak GPU |
| Put a fire after Fahrenheit 451 along the bottom of the Desktop app | [desktop-fourfiveone](https://github.com/MoebiuS451/claude-desktop-fourfiveone) | Desktop app with a GPU that plays theme shaders; still picture otherwise |

### [Claude Image View](https://github.com/jarrodwatts/claude-image-view) · jarrodwatts

Shows numbered thumbnails of pasted images above the prompt. They preserve aspect ratios, fit the available space, and clear when you send the prompt or remove the tags.

```text
/plugin marketplace add jarrodwatts/claude-image-view
/plugin install image-view
```

Requires macOS or Linux and a terminal with the kitty graphics protocol, such as Ghostty or kitty. Other terminals show image tags in tiles. Claude Desktop already has previews, so this mod draws nothing there. The author documents prompt/cache reads, no network requests or file writes, and a one-time `id -u` call if `CLAUDE_CODE_TMPDIR` is unset. **MIT.**

### [terminal-browser](https://github.com/zenbu-labs/terminal-browser/blob/main/claude-code-plugin/README.md) · zenbu-labs

Open `/browser localhost:3000` to keep a live web preview beside the conversation, or view a local HTML plan. The browser also offers CLI actions for agent interaction.

Install the browser binary first, for example with `brew install terminal-browser`, then install the mod:

```text
/plugin marketplace add zenbu-labs/terminal-browser
/plugin install terminal-browser@terminal-browser
```

Requires a terminal supporting kitty graphics **and Unicode placeholders**. The plugin communicates with the browser through a local HTTP server; visited websites make network requests. Upstream documents mouse-position and multiplexer limitations. **MIT; early-access documentation.**

### [cc-pr-tracker](https://github.com/sezaakgun/cc-pr-tracker) · sezaakgun

Paste a PR URL as the whole prompt to watch its merge state, review decision and required checks above the input. The mod consumes that prompt without a model turn, refreshes every minute, and alerts on changes. Paste the URL again to stop watching.

```text
/plugin marketplace add sezaakgun/cc-pr-tracker
/plugin install cc-pr-tracker@cc-pr-tracker
```

Requires `gh` authenticated for the repositories you watch. GitHub reads use your CLI access; sound and cmux notifications are optional. Upstream reports testing on 2.1.269. **MIT; early-access documentation.**

### [claude-mermaid](https://github.com/galElmalah/claude-mods) · galElmalah

Draws Mermaid blocks Claude writes as box-art diagrams where the code fence would appear in the transcript. Useful for following architecture and flow explanations inside a terminal.

```text
/plugin marketplace add galElmalah/claude-mods
/plugin install claude-mermaid@claude-mods
```

This is the diagram renderer from the author's two-mod marketplace. **MIT; early-access documentation.**

### [claude-queue](https://github.com/galElmalah/claude-mods/tree/main/claude-queue) · galElmalah

Use `/q <text>` while Claude works to hold a follow-up for a later turn. Reorder, edit or remove entries in the band, or use `/q clear`. The mod automatically submits queued prompts when the current turn and tracked background work finish; it can also run queued slash commands.

```text
/plugin marketplace add galElmalah/claude-mods
/plugin install claude-queue@claude-mods
```

Interactive terminal only; text only. Upstream documents plugin-prompt rate limits and warns that interrupting a turn with Esc can still drain the queue. **MIT; early-access documentation.**

### [prismantis](https://github.com/NahumLitvin/prismantis) · NahumLitvin

Restyles replies with themed tables, highlighted code, diagrams, charts and copy buttons. Try `/prismantis theme nord` to switch palettes.

```text
/plugin marketplace add NahumLitvin/prismantis
/plugin install prismantis@prismantis
```

Requires 2.1.287+. Its parser is not full CommonMark. The `diagramHints` option adds a model-only prompt note encouraging diagrams, so the default behavior also changes model context. **MIT**, with bundled-code notices in the upstream repository.

### [cctop](https://github.com/tomstagl/cctop) · tomstagl

Use `/cctop` for a dashboard of context, cost, cache activity, rate limits, tool latency and subagents. This is **tomstagl's cctop**; other unrelated projects use the same name.

Install the binary with `brew install tomstagl/tap/cctop` or `cargo install cctop`, then:

```text
/plugin marketplace add tomstagl/cctop
/plugin install cctop
```

Upstream describes an in-app panel with a terminal-split fallback; the latter needs a supported multiplexer or terminal. It reads local session data, and some forecasts and token calculations are explicitly estimates. **MIT.**

### [Flightdeck](https://github.com/scasella/claude-flightdeck) · scasella

Use `/flightdeck` to see subagent cards or swimlanes, permission verdicts, context/cost readings and turn receipts. Useful when delegated work is hard to follow from the transcript alone.

```text
/plugin marketplace add scasella/claude-flightdeck
/plugin install flightdeck@claude-flightdeck
```

Requires 2.1.287+. The author documents observing prompts, tool inputs and session events, with no file access, subprocesses, network requests or model calls. It shows permission outcomes without approving or blocking calls. Some advisor moments are labelled as inferred. **MIT.**

### [aside](https://github.com/JayDoubleu/aside) · JayDoubleu

Use `/aside what has changed so far?` for a side conversation about the session. A tool-less model fork answers without inserting the question or answer into the main thread.

```text
/plugin marketplace add JayDoubleu/aside
/plugin install aside@aside
```

Side answers incur model usage. During later running turns, a fork sees the last completed turn; before the first completion, the default fallback sends transcript text to a model. A side-by-side pane needs 110 columns, otherwise it opens inline. Upstream reports testing on 2.1.270. **MIT; early-access documentation.**

### [secret-redactor](https://github.com/ray-amjad/awesome-claude-code-function-hooks/tree/main/plugins/secret-redactor) · ray-amjad

Replaces detected secrets, emails and IPs in prompts, context and tool results with stable placeholders. By default, real values are restored in tool inputs so commands can still use them.

```text
/plugin marketplace add ray-amjad/awesome-claude-code-function-hooks
/plugin install secret-redactor@awesome-claude-code-function-hooks
```

The mapping stays in session memory and disappears on restart. Detection uses patterns and entropy heuristics, with configurable exceptions; it does not promise to catch every sensitive value or redact secrets the model generates. **MIT; early-access documentation.**

### [pixelband](https://github.com/furqan-khan07/pixelband) · furqan-khan07

Put an animated scene, your own image or a GIF above the prompt. Scenes react to working, completed and error states. Try `/pixelband scene city` or open `/pixelband` for controls.

```text
/plugin marketplace add furqan-khan07/pixelband
/plugin install pixelband@pixelband
```

Requires 2.1.287+. Upstream documents terminal and Desktop Code support, local image reads and saved settings. PNG/GIF decoding is built in; other image formats use macOS `sips` or ImageMagick on Linux. **MIT.**

### [Mindful Claude](https://github.com/halluton/Mindful-Claude) · halluton

Displays a breathing animation while Claude works and removes it when the reply arrives. `/breathe box` selects a four-phase exercise; `/breathe off` hides the band.

```text
/plugin marketplace add halluton/Mindful-Claude
/plugin install mindful-claude@mindful-claude
```

Settings persist across sessions. **MIT; early-access documentation.**

### [Intermission](https://github.com/jarrodwatts/intermission) · jarrodwatts

Opens a Doom deathmatch pane while Claude works, using Odamex and Freedoom. The game returns focus when Claude finishes or needs input, such as a permission response. Enable it with `/intermission`; disable it with `/intermission off`.

The author documents this installation command:

```text
/plugin install intermission --marketplace jarrodwatts/intermission
```

Requires Claude Code 2.1.287+, macOS 15+ on Apple Silicon or Intel, and Ghostty or kitty. First activation downloads about 20 MB of game files and starts a native engine. Multiplayer connects over UDP to a shared server. The author says session/project data is not sent. **Mod: MIT; Odamex and engine changes: GPL-2.0; Freedoom: BSD-3-Clause.**

### [claude-doom](https://github.com/ChaseWNorton/claude-doom) · ChaseWNorton

Runs the original Doom engine with Freedoom game data in a local `/doom` pane. Playing makes no model calls. The published alpha targets **Apple Silicon Macs, macOS 14+, Node.js 22+ and an authenticated Claude session**.

```text
/plugin marketplace add ChaseWNorton/claude-doom
/plugin install doom@faros-labs
```

The author tests on **Claude Code 2.1.278** with early-access and fullscreen-rendering flags. Its release launcher, `bash scripts/play.sh`, checks the included engine and uses or installs that pinned runtime. Compatibility with 2.1.287+ is unverified. Requires true color and mouse reporting; the recommended terminal is at least 110 columns × 50 rows. A local Node bridge starts the native engine. The alpha has no audio and discards saves/settings on close. **Mod/engine: GPL-2.0-or-later; Freedoom data: permissive BSD license.**

### [cadence](https://github.com/MoebiuS451/cadence) · MoebiuS451

A band above the prompt shows how much of the 7-day and 5-hour usage is left and when each window resets, whether the prompt cache is warm or cold, and what the next message would cost to re-cache. Two looks: one that follows the current Claude theme, and Ribbon's original band. A fork of [Ribbon](https://github.com/robonuggets/ribbon).

```text
/plugin marketplace add MoebiuS451/cadence
/plugin install cadence@cadence
```

Usage comes from Claude Code itself (`session.usage()`, `session.measure`); the author documents no token read and no network call. Cache warmth assumes a 60-minute lifetime and costs come from a fixed price table: both are estimates. The **Burn** button opens the separate Agent Burn Windows app and is the only time the mod runs a program (PowerShell); set `burnButton` to `false` to hide it. **MIT.**

### [desktop-blue-marble](https://github.com/MoebiuS451/claude-desktop-blue-marble) · MoebiuS451

Puts the Earth seen from orbit behind the Desktop app, traced on the GPU: atmosphere at the limb, sun glint, two cloud layers, aurora, the Moon and a sunrise, in six slow camera sequences. The pointer drags a thunderstorm through the clouds; a click winds up a cyclone. An orbit ring shows context use against a relaunch threshold, and the planet freezes when the prompt cache has gone cold.

```text
/plugin marketplace add MoebiuS451/claude-desktop-blue-marble
/plugin install desktop-blue-marble@desktop-blue-marble
```

Requires 2.1.275+ and a GPU that plays theme shaders (about 9 ms a frame on a fast GPU); under Reduce Motion or on a weak GPU the app shows a still world map. The author documents no network access and no process; the only file access is the last-modified time of the thread's own transcript, and the only state is each thread's last request time in the mod's store. Disable other backdrop mods first. **MIT.**

### [desktop-event-horizon](https://github.com/MoebiuS451/claude-desktop-event-horizon) · MoebiuS451

Puts a supermassive black hole behind the Desktop app. Light rays are traced through Schwarzschild spacetime on the GPU: an accretion disk lensed into its double arch, a photon ring and lensed stars, in five views (equatorial, inclined, polar, grazing, eclipse). The pointer slows time around it; a click feeds it a stream of matter. Light mode shows a photographic negative, and the scene is redshifted when the prompt cache has gone cold.

```text
/plugin marketplace add MoebiuS451/claude-desktop-event-horizon
/plugin install desktop-event-horizon@desktop-event-horizon
```

Requires 2.1.275+ and a GPU that plays theme shaders (measured 1.4-1.6 ms a frame at 720p on an RTX 2080); otherwise a still SVG. The author documents no network access, no `eval` and no process; the only file access is the last-modified time of the thread's own transcript. Disable other backdrop mods first. **MIT.**

### [desktop-matrix-rain](https://github.com/MoebiuS451/claude-desktop-matrix-rain) · MoebiuS451

A phosphor-green theme, dark or light, with digital rain behind the Desktop app: a fixed glyph grid with white heads and fading trails, columns that part under the pointer and a ripple on each click, plus a context gauge.

```text
/plugin marketplace add MoebiuS451/claude-desktop-matrix-rain
/plugin install desktop-matrix-rain@desktop-matrix-rain
```

The rain runs on the GPU; under Reduce Motion or on a weak GPU a lighter SVG version takes over. Terminal and editor extensions draw no theme. The author documents no file written, no program run and nothing sent over the network; it reads only the last-modified time of the thread's own transcript. **MIT.**

### [desktop-fourfiveone](https://github.com/MoebiuS451/claude-desktop-fourfiveone) · MoebiuS451

Puts a fire after Fahrenheit 451 along the bottom of the Desktop app: a fluid simulated on the GPU every frame, black-body flames in high dynamic range, rising embers, smoke and heat haze, over a blue-black night or a page scorched along its edge. The pointer fans the flames; a click drops a book page that burns in the fire. The context gauge is a heat halo, a burn front and a reading of the context in thousands of tokens shown as degrees Fahrenheit.

```text
/plugin marketplace add MoebiuS451/claude-desktop-fourfiveone
/plugin install desktop-fourfiveone@desktop-fourfiveone
```

Requires a GPU that plays theme shaders; under Reduce Motion or on a weak GPU the app shows a still picture. The author documents no network call, no process and no file written; the only file access is the last-modified time of the thread's own transcript, and the only state is each thread's last request time and the settings chosen with `/desktop-fourfiveone` in the mod's store. Disable other backdrop mods first. **MIT.**

## Built-in option: You should know

[Anthropic documents `cc-plugin-you-should-know`](https://code.claude.com/docs/en/plugins/mods/overview#mods-built-into-claude-code) as a side agent that observes longer-running work and puts potentially overlooked information above the prompt. It is disabled by default and may depend on organization availability. Check `/plugin` → Installed → Show disabled, then enable it if present:

```text
/plugin enable cc-plugin-you-should-know@builtin
```

This is an Anthropic built-in, separate from the 19 external community projects and the 70 plugins bundled here. We have not enabled or measured its model usage or runtime behavior.

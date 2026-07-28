<html><head></head><body><h1>Getting Started (No Coding Required)</h1>
<p>This page is for trying tuicc out and making it look/feel the way you want, without needing to read or understand any code. If you're comfortable with terminals but that's about it, this page is for you.</p>
<h2>What you need first</h2>
<p>tuicc currently works on <strong>sway</strong> and <strong>i3</strong> (other window managers are coming — see the <a href="https://github.com/Lshika-linux/tuicc">main README</a>). You need a working sway or i3 session already running.</p>
<h2>Installing</h2>
<p>Open a terminal and run these lines one at a time:</p>
<pre><code class="language-bash">git clone https://github.com/Lshika-linux/tuicc
cd tuicc
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
</code></pre>
<p>That downloads tuicc and sets up everything it needs, in its own isolated folder — it won't interfere with anything else on your system.</p>
<h2>Telling tuicc which window manager you use</h2>
<p>Before running it for the first time, open <code>~/.config/tuicc/config.toml</code> (it gets created the first time you run <code>python main.py</code>, so if it's not there yet, run tuicc once, close it, then come back to this step) and find the <code>[wm]</code> section near the top:</p>
<pre><code>[wm]
provider = "sway"
</code></pre>
<p>If you use i3 instead, change that line to:</p>
<pre><code>[wm]
provider = "i3"
</code></pre>
<p>Save the file. That's the only thing tuicc needs to know about your setup — everything else works the same either way.</p>
<h2>Running it</h2>
<p>Every time you want to open tuicc, from the <code>tuicc</code> folder:</p>
<pre><code class="language-bash">source .venv/bin/activate
python main.py
</code></pre>
<p>(The <code>source .venv/bin/activate</code> part only matters if you opened a fresh terminal — you don't need it again if you're already in the same terminal window from the install step.)</p>
<h2>Controls</h2>

Key | What it does
-- | --
Tab | Move to the next item in the section you're currently in
Shift+Tab | Jump to a different section (workspaces, preview, quick actions)
Arrow keys | Move around — between windows in the preview, or back to the workspace list
Enter | Do the selected thing — switch to that workspace, focus that window, or run that quick action
q | Close tuicc without doing anything


<p>If a quick action asks "Run Shutdown? Y/N" or similar, press <strong>y</strong> to confirm or <strong>n</strong> to cancel — this only happens for things that can't be undone, like shutting down.</p>
<h2>Changing colors and other settings</h2>
<p>Everything customizable lives in one plain text file:</p>
<pre><code>~/.config/tuicc/config.toml
</code></pre>
<p>Open it with any text editor (even a simple one like <code>nano ~/.config/tuicc/config.toml</code> from the terminal, or a graphical text editor if you prefer). This file gets created automatically the first time you run tuicc — you don't need to make it yourself.</p>
<h3>Changing a color</h3>
<p>Find the <code>[theme]</code> section. Each line is one color you can change:</p>
<pre><code>[theme]
accent = "cyan"
selected = "blue"
urgent = "red"
</code></pre>
<p>Change <code>"cyan"</code> to any of: <code>black</code>, <code>red</code>, <code>green</code>, <code>yellow</code>, <code>blue</code>, <code>magenta</code>, <code>cyan</code>, <code>white</code>. Save the file, then run <code>python main.py</code> again to see the change — it applies immediately, no reinstalling needed.</p>
<p>If you want a color that isn't in that list, you can also use a color code like <code>"#7dd3fc"</code> — if you don't know what that means, a quick web search for "hex color picker" will get you one to copy.</p>
<h3>Changing what quick actions are available</h3>
<p>Find the <code>[[quick_actions.action]]</code> blocks near the bottom of the file. Each one looks like this:</p>
<pre><code>[[quick_actions.action]]
label = "Lock"
icon = ""
command = "swaylock"
confirm = false
</code></pre>
<ul>
<li><code>label</code> is what you see on screen.</li>
<li><code>command</code> is what actually runs — if you know the terminal command for something (like locking your screen or opening an app), you can put it here.</li>
<li><code>confirm = true</code> makes it ask "are you sure?" first — good for anything you don't want to trigger by accident, like shutting down.</li>
</ul>
<p>You can copy one of these blocks, paste it below the others, and change the details to add a new action.</p>
<h2>If something breaks after you edit the config</h2>
<p>The most common issue: if tuicc shows an error and won't start after you edit <code>config.toml</code>, you likely broke the file's formatting somewhere (a missing quote mark, for example). The safest fix:</p>
<pre><code class="language-bash">rm ~/.config/tuicc/config.toml
python main.py
</code></pre>
<p>This deletes your edited version and lets tuicc regenerate a fresh, working default — you'll need to redo your changes, <strong>including the <code>provider</code> line above</strong> if you'd set it to <code>"i3"</code>, since the fresh default is <code>"sway"</code>.</p>
<h2>Want more detail?</h2>
<ul>
<li><a>Config Reference</a> — every single option, spelled out in full</li>
<li><a>Keybindings</a> — a deeper look at exactly how navigation decides where to go</li>
</ul>
<p>If you get stuck on something this page doesn't cover, <a href="https://github.com/Lshika-linux/tuicc/issues">open an issue</a> — genuinely, no question is too basic.</p></body></html># Getting Started (No Coding Required)

This page is for trying tuicc out and making it look/feel the way you want, without needing to read or understand any code. If you're comfortable with terminals but that's about it, this page is for you.

## What you need first

tuicc currently works on **sway** and **i3** (other window managers are coming — see the [[main README](https://github.com/Lshika-linux/tuicc)](https://github.com/Lshika-linux/tuicc)). You need a working sway or i3 session already running.

## Installing

Open a terminal and run these lines one at a time:

```bash
git clone https://github.com/Lshika-linux/tuicc
cd tuicc
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

That downloads tuicc and sets up everything it needs, in its own isolated folder — it won't interfere with anything else on your system.

## Telling tuicc which window manager you use

Before running it for the first time, open `~/.config/tuicc/config.toml` (it gets created the first time you run `python main.py`, so if it's not there yet, run tuicc once, close it, then come back to this step) and find the `[wm]` section near the top:

```
[wm]
provider = "sway"
```

If you use i3 instead, change that line to:

```
[wm]
provider = "i3"
```

Save the file. That's the only thing tuicc needs to know about your setup — everything else works the same either way.

## Running it

Every time you want to open tuicc, from the `tuicc` folder:

```bash
source .venv/bin/activate
python main.py
```

(The `source .venv/bin/activate` part only matters if you opened a fresh terminal — you don't need it again if you're already in the same terminal window from the install step.)

## Controls

| Key | What it does |
|---|---|
| **Tab** | Move to the next item in the section you're currently in |
| **Shift+Tab** | Jump to a different section (workspaces, preview, quick actions) |
| **Arrow keys** | Move around — between windows in the preview, or back to the workspace list |
| **Enter** | Do the selected thing — switch to that workspace, focus that window, or run that quick action |
| **q** | Close tuicc without doing anything |

If a quick action asks "Run Shutdown? Y/N" or similar, press **y** to confirm or **n** to cancel — this only happens for things that can't be undone, like shutting down.

## Changing colors and other settings

Everything customizable lives in one plain text file:

```
~/.config/tuicc/config.toml
```

Open it with any text editor (even a simple one like `nano ~/.config/tuicc/config.toml` from the terminal, or a graphical text editor if you prefer). This file gets created automatically the first time you run tuicc — you don't need to make it yourself.

### Changing a color

Find the `[theme]` section. Each line is one color you can change:

```
[theme]
accent = "cyan"
selected = "blue"
urgent = "red"
```

Change `"cyan"` to any of: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`. Save the file, then run `python main.py` again to see the change — it applies immediately, no reinstalling needed.

If you want a color that isn't in that list, you can also use a color code like `"#7dd3fc"` — if you don't know what that means, a quick web search for "hex color picker" will get you one to copy.

### Changing what quick actions are available

Find the `[[quick_actions.action]]` blocks near the bottom of the file. Each one looks like this:

```
[[quick_actions.action]]
label = "Lock"
icon = ""
command = "swaylock"
confirm = false
```

- `label` is what you see on screen.
- `command` is what actually runs — if you know the terminal command for something (like locking your screen or opening an app), you can put it here.
- `confirm = true` makes it ask "are you sure?" first — good for anything you don't want to trigger by accident, like shutting down.

You can copy one of these blocks, paste it below the others, and change the details to add a new action.

## If something breaks after you edit the config

The most common issue: if tuicc shows an error and won't start after you edit `config.toml`, you likely broke the file's formatting somewhere (a missing quote mark, for example). The safest fix:

```bash
rm ~/.config/tuicc/config.toml
python main.py
```

This deletes your edited version and lets tuicc regenerate a fresh, working default — you'll need to redo your changes, **including the `provider` line above** if you'd set it to `"i3"`, since the fresh default is `"sway"`.

## Want more detail?

- [Config Reference](Config-Reference) — every single option, spelled out in full
- [Keybindings](Keybindings) — a deeper look at exactly how navigation decides where to go

If you get stuck on something this page doesn't cover, [[open an issue](https://github.com/Lshika-linux/tuicc/issues)](https://github.com/Lshika-linux/tuicc/issues) — genuinely, no question is too basic.
<html><head></head><body><h1>Writing a Module</h1>
<p>A module is a self-contained file under <code>src/tuicc/modules/</code> that owns two things: how it draws itself, and where its own focusable items are. The core (<code>main.py</code>, <code>render.py</code>) never knows a specific module exists beyond its name in a registry — this page explains the contract a module needs to follow, using the three built-in modules as worked examples.</p>
<h2>The contract: two functions</h2>
<pre><code class="language-python">def draw(stdscr, box, ctx, module_name):
    ...

def nav_items(box, ctx, module_name) -&gt; list[NavItem]:
    ...
</code></pre>
<p>That's the entire interface. No base class, no required inheritance — <code>render.py</code>'s registries just need something callable with this shape.</p>
<p><strong><code>box</code></strong> is <code>(x, y, w, h)</code> in absolute terminal cells — where your module's territory starts and how big it is. Everything you draw should stay inside it.</p>
<p><strong><code>ctx</code></strong> is a <code>RenderContext</code> (see <a>Architecture</a> for why it exists) carrying everything shared across all modules this frame:</p>

Field | What it is
-- | --
ctx.state | Current WMState — regions and windows, from the provider
ctx.selected_id | The NavItem.id currently selected, or None
ctx.focus_id | Which region's contents should currently be shown (may differ from what sway itself reports as focused — see Architecture)
ctx.theme | dict of role → curses color pair, e.g. ctx.theme.get("accent", 0)
ctx.config | The full resolved Config — your module's own settings live here if you add any
ctx.pending_confirm | Set if a confirmation prompt is currently pending (see quick_actions.py for the pattern)
ctx.active_module | Name of the module Shift+Tab last landed on


<p>Take only what you need; ignore the rest. A module that doesn't care about <code>pending_confirm</code> never has to mention it.</p>
<p><strong><code>module_name</code></strong> is your module's own registered name, passed separately from <code>ctx</code> because it's specific to this one call, not shared frame-wide state (see <a>Architecture</a> for the reasoning). Its main use: comparing against <code>ctx.active_module</code> to decide whether to draw yourself as "active."</p>
<h2>A minimal complete module</h2>
<p>Here's the smallest real module that does something — a clock, showing only the current time, with no navigable items:</p>
<pre><code class="language-python">"""Clock module: shows the current time. No navigable items."""

import curses
from datetime import datetime

from tuicc.navigation import NavItem
from tuicc.render_utils import draw_box_outline


def draw(stdscr, box, ctx, module_name):
    x, y, w, h = box
    theme = ctx.theme or {}

    is_active = module_name == ctx.active_module
    outer_color = theme.get("border_selected", 0) if is_active else theme.get("border", 0)
    draw_box_outline(stdscr, y, x, h, w, outer_color)

    now = datetime.now().strftime("%H:%M:%S")
    try:
        stdscr.addstr(y + 1, x + 1, now[:max(w - 2, 0)], theme.get("text", 0))
    except curses.error:
        pass


def nav_items(box, ctx, module_name) -&gt; list[NavItem]:
    return []
</code></pre>
<p>Register it:</p>
<pre><code class="language-python"># render.py
from tuicc.modules import sidebar, preview, quick_actions, clock

MODULES = {
    "sidebar": sidebar.draw,
    "preview": preview.draw,
    "quick_actions": quick_actions.draw,
    "clock": clock.draw,
}

NAV_PROVIDERS = {
    "sidebar": sidebar.nav_items,
    "preview": preview.nav_items,
    "quick_actions": quick_actions.nav_items,
    "clock": clock.nav_items,
}
</code></pre>
<p>Add it to a preset:</p>
<pre><code class="language-toml"># presets/1.toml
[[box]]
name = "clock"
x = 0.8
y = 0.0
w = 0.2
h = 0.1
</code></pre>
<p>That's the whole integration. <code>main.py</code> and <code>draw_all()</code>/<code>collect_nav_items()</code> never needed to change — see <a>Architecture</a> for why that's true by design, not luck.</p>
<h2>Reporting focusable items</h2>
<p>If your module has things a user should be able to select — <code>sidebar.py</code>'s workspaces, <code>quick_actions.py</code>'s commands — report them as <code>NavItem</code>s with positions matching what you actually drew, so keyboard navigation lands where the user visually expects:</p>
<pre><code class="language-python">from tuicc.navigation import NavItem

def nav_items(box, ctx, module_name) -&gt; list[NavItem]:
    x, y, w, h = box
    items = []
    for i, thing in enumerate(your_things):
        items.append(NavItem(
            id=f"{module_name}:{i}",             # unique, prefixed by module name
            rect=(x + 1, y + 1 + i, w - 2, 1),    # match where you'll actually draw it
            focus_target=thing.some_id,           # what this item "means" to other code
            target_kind="region",                 # see below
        ))
    return items
</code></pre>
<p><strong>Prefix your <code>id</code>s with your module's name</strong> (<code>f"{module_name}:{i}"</code>), the same way <code>sidebar:1</code> and <code>preview:23</code> avoid collisions today. <code>main.py</code> and other modules parse the module name back out of an <code>id</code> via <code>item.id.split(":")[0]</code> in a few places (module switching, Tab-within-module) — keeping this convention means your module works with that code for free.</p>
<h3><code>target_kind</code></h3>
<p><code>target_kind</code> tells <code>main.py</code> what pressing confirm on this item should <em>do</em>. Built-in kinds: <code>"region"</code> (switch workspace) and <code>"window"</code> (focus a window) are handled by <code>BASE_HANDLERS</code> in <code>actions.py</code>, since any module reporting one of these wants the same underlying behavior.</p>
<p>If your module needs its own kind of action — like <code>quick_actions.py</code>'s <code>"action"</code> kind, which runs a shell command and can pause for a Y/N confirmation first — your module registers its own handler instead of touching <code>main.py</code> at all:</p>
<pre><code class="language-python"># your_module.py
TARGET_KIND = "your_kind"

def handle(provider, item, cfg):
    # do whatever pressing confirm should do
    ...
    return should_exit, pending_confirm_or_None
</code></pre>
<pre><code class="language-python"># render.py
from tuicc.modules import sidebar, preview, quick_actions, your_module
from tuicc.actions import BASE_HANDLERS

ACTION_HANDLERS = dict(BASE_HANDLERS)
ACTION_HANDLERS[quick_actions.TARGET_KIND] = quick_actions.handle
ACTION_HANDLERS[your_module.TARGET_KIND] = your_module.handle   # add this line
</code></pre>
<p><code>handle()</code> returns a <code>(should_exit, pending)</code> tuple: <code>should_exit=True</code> means tuicc exits right after (like switching workspace or running a command). <code>pending</code>, if not <code>None</code>, becomes the new <code>ctx.pending_confirm</code> — see <code>quick_actions.py</code> for how that's used to show a confirmation prompt instead of running immediately. <code>main.py</code> itself never branches on <code>target_kind</code> — it just looks up <code>ACTION_HANDLERS.get(item.target_kind)</code> and calls whatever it finds.</p>
<p>If your module's items are purely informational (nothing to <em>do</em> on confirm — like the clock above), just return <code>[]</code> from <code>nav_items()</code> and skip <code>target_kind</code> entirely.</p>
<h2>Drawing patterns worth reusing</h2>
<p><strong>Item boxes.</strong> <code>sidebar.py</code> and <code>quick_actions.py</code> both draw each item inside its own small box rather than a bare line of text, using a shared <code>ITEM_HEIGHT</code> constant and computing each item's <code>y</code> as <code>y + 1 + i * ITEM_HEIGHT</code>. If you're listing multiple selectable things, this is the established look — copy the pattern rather than inventing a new one, for visual consistency across modules.</p>
<p><strong>Centered text.</strong> For text centered within a box (used for quick-action labels):</p>
<pre><code class="language-python">def _centered_x(box_x, box_w, text):
    padding = max(box_w - len(text), 0)
    return box_x + padding // 2
</code></pre>
<p><strong>Filled boxes.</strong> <code>render_utils.py</code> has <code>draw_filled_box()</code> alongside <code>draw_box_outline()</code> for when you need a solid background, not just an outline — used for floating windows in <code>preview.py</code> so they visually sit "on top" of whatever's beneath them.</p>
<p><strong>Always wrap <code>addstr()</code> in try/except <code>curses.error</code>.</strong> Terminal edges and off-by-one sizing cause <code>addstr()</code> to fail in ways that are annoying but harmless to ignore — every built-in module does this, and yours should too.</p>
<h2>Module-specific config</h2>
<p>If your module needs its own settings, add a section to <code>config.toml</code> and read it in <code>config.py</code> the same way <code>quick_actions</code> does — resolve raw TOML into whatever shape your module wants, store it on <code>Config</code>, and read it from <code>ctx.config</code> inside your module. See <a>Config Reference</a> for the pattern, and keep the same principle the rest of tuicc follows: config.py is where parsing happens, modules just consume already-resolved values.</p>
<h2>Testing without curses</h2>
<p><code>nav_items()</code> doesn't touch curses at all, so you can sanity-check it in a plain REPL before worrying about how anything looks:</p>
<pre><code class="language-python">&gt;&gt;&gt; import sys; sys.path.insert(0, "src")
&gt;&gt;&gt; from tuicc.config import load_config
&gt;&gt;&gt; from tuicc.providers.registry import build_provider
&gt;&gt;&gt; from tuicc.context import RenderContext
&gt;&gt;&gt; from tuicc.modules import your_module
&gt;&gt;&gt; cfg = load_config()
&gt;&gt;&gt; state = build_provider(cfg.provider_name).get_state()
&gt;&gt;&gt; ctx = RenderContext(state=state, selected_id=None, focus_id=None, theme={}, config=cfg)
&gt;&gt;&gt; your_module.nav_items((0, 0, 20, 10), ctx, "your_module")
</code></pre>
<p><code>draw()</code> needs a real <code>stdscr</code>, so that part you do need to check by actually running <code>python main.py</code> — but confirming your <code>nav_items()</code> returns sensible <code>NavItem</code>s first means you're not debugging two problems (positions and rendering) at once.</p></body></html>
# Adding a Regime Change Opportunity (RCO)

## Overview

Adding a new opportunity takes three edits in two files. The diplomatic action, the daily sync, the alert and the localisation all pick it up automatically.

| # | File | What you add |
| --- | --- | --- |
| 1 | `common/scripted_triggers/RCO_triggers.txt` | One trigger that is true when the button should exist on a target |
| 2 | `common/scripted_triggers/RCO_triggers.txt` | One line in `RCO_any` |
| 3 | `common/scripted_effects/RCO_effects.txt` | One `else_if` branch in `RCO_fire` |

Scope everywhere: **THIS = the target country**, **ROOT = the sender** (SOV today, USA later).

```mermaid
flowchart LR
  A[on_daily<br/>SOV / USA] --> B[RCO_sync]
  B -->|RCO_any = yes| C[flag RCO_open_TAG<br/>on target]
  C --> D[Button visible<br/>+ topbar alert]
  D -->|player clicks| E[RCO_fire]
  E --> F[effect + done flag<br/>on sender]
  F --> B
```

Every day `RCO_sync` checks each country against `RCO_any`. It flags targets, updates the alert, and `RCO_fire` runs the right branch when the button is used.

## Step 1 — Write the trigger

Add one scripted trigger to `RCO_triggers.txt`, above the `RCO_any` block. Name it `RCO_<SENDER>_<name>`. It must contain four things:

1. **Target check**: which countries get the button (`original_tag`).
2. **Sender check**: `ROOT = { original_tag = ... }`.
3. **Done flag**: `ROOT` does not have the flag your effect sets, so the button goes away after use.
4. **Live conditions**: dates, surrender progress, leaders, anything else.

Template (a made-up Hungary example):

```
# --- Hungary 1956 ---------------------------------------------------------
RCO_SOV_hungary56 = {
	original_tag = HUN						# 1. target
	ROOT = {
		original_tag = SOV					# 2. sender
		NOT = { has_country_flag = SOV_HUN56_intervened }	# 3. done flag
	}
	date > 1956.10.1						# 4. live conditions
	date < 1957.1.1
	has_stability < 0.3
}
```

If a condition checks a country other than the target, add `country_exists = TAG` before scoping into it, like the Greece and China triggers do.

## Step 2 — Add it to RCO_any

Add one line inside the `OR` of `RCO_any`, at the bottom of `RCO_triggers.txt`:

```
RCO_any = {
	OR = {
		RCO_SOV_greece = yes
		...
		RCO_SOV_hungary56 = yes		# new
	}
}
```

This is what shows the button, flags the target and shows the alert.

## Step 3 — Add the branch in RCO_fire

In `RCO_effects.txt`, add one `else_if` to `RCO_fire`. Put it after the last branch and **above** the final `RCO_sync = yes` line. Its limit must be the same trigger as Step 1.

```
	else_if = {
		limit = { RCO_SOV_hungary56 = yes }
		ROOT = {
			country_event = SOV_HUN.1
			set_country_flag = SOV_HUN56_intervened	# the done flag from Step 1
		}
	}
```

- Run the effect inside `ROOT = { }`. That makes the sender get the event, not the target.
- Always set the done flag here, even if the event also sets it. The button closes on every target at once only if the flag is set before `RCO_sync` runs.
- To fire an event on another country, scope to it inside ROOT: `YUG = { country_event = TUR_SOV.11 }`.

That's it. Do not touch the diplomatic action, `RCO_sync`, the on_action or the GUI.

## Rules and pitfalls

| Rule | Why | How to check |
| --- | --- | --- |
| Two opportunities must never be true for the same target at the same time | `RCO_fire` runs only the first matching branch, so the second one could never fire | If you reuse a target, give the two triggers windows that don't overlap. Example: WGR 1949 is `date < 1951.1.1`, the Stalin Note is `date > 1952.1.1` |
| Never put a bare `if` inside an `OR` in a trigger | In a trigger, `if` returns true when its limit is false, so the whole `OR` passes | Use plain conditions or `AND = { }` blocks |
| Use `original_tag`, not `tag` | Civil-war and dynamic countries (D01...) keep their original tag | Target and sender checks both use `original_tag` |
| Never write `>=` or `<=` | The HOI4 parser rejects them and throws away the rest of the file | Write `NOT = { x < y }` instead |
| Put the array count on the left: `RCO_targets^num > x` | `x < RCO_targets^num` fails to parse in scripted GUIs | Search for `^num` on the right side |
| Every new done flag must be unique | A shared flag would close two opportunities at once | Grep the flag name before using it |

A new sender (for example USA) needs nothing special. Write the triggers with `ROOT = { original_tag = USA }`. The on_action already runs for USA.

## Testing checklist

Play as the sender, set up the conditions (console, save edit or a test start date), then unpause for one day.

- [ ] `error.log` has no lines about `RCO_triggers.txt` or `RCO_effects.txt`.
- [ ] `game.log` shows `RCO open: target=<TAG> sender=<TAG>` for each target.
- [ ] The topbar alert appears and its tooltip lists the target.
- [ ] The target's diplomacy screen shows **Regime Change Opportunity**, and it is clickable.
- [ ] Using it fires your effect once. The button disappears on **every** target of that opportunity at once, and `game.log` shows `RCO closed`.
- [ ] When the conditions stop being true (date passes, etc.), the button and alert go away the next day.

## Reference — what makes up the system

You only ever edit the first two files.

| File | Contents | Edit when adding? |
| --- | --- | --- |
| `common/scripted_triggers/RCO_triggers.txt` | One trigger per opportunity + `RCO_any` | Yes |
| `common/scripted_effects/RCO_effects.txt` | `RCO_sync` (generic) + `RCO_fire` (one branch per opportunity) | Yes, `RCO_fire` only |
| `common/on_actions/RCO_on_actions.txt` | `on_daily` for SOV and USA, which calls `RCO_sync` | No |
| `common/scripted_diplomatic_actions/scripted_diplomatic_actions.txt` | `opt_regime_change_opportunity` | No |
| `common/scripted_guis/RCO_alert_gui.txt` | Topbar alert; right-click dismisses it | No |
| `interface/RCO_alert.gui`, `interface/RCO_alert.gfx`, `gfx/interface/alerts/RCO_alert.dds` | Alert window, sprite, icon | No |
| `common/scripted_localisation/RCO_scripted_loc.txt` | Target list in the alert tooltip | No |
| `localisation/english/RCO_l_english.yml` | Alert tooltip + action name | No |

Flags and variables the system uses:

| Name | On | Meaning |
| --- | --- | --- |
| `RCO_open_<sender tag>` | Target | Button is visible for that sender |
| `RCO_any_open` | Sender | At least one target is open, so the alert shows |
| `RCO_alert_dismissed` | Sender | Player right-clicked the alert; cleared when a new target opens |
| `RCO_targets` (array) | Sender | Open targets, used by the tooltip |
| `<your done flag>` | Sender | Opportunity already used |

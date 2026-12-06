# Factions

Code: `common/scripted_effects/00_scripted_effects.txt`, `common/scripted_effects/NATO_scripted_effects.txt`

Don't use vanilla `leave_faction` or `dismantle_faction` directly. Use the CWIC effects below.

## Effects

| Effect | Does |
| --- | --- |
| `cwic_leave_faction = yes` | The country leaves its faction. If it's in NATO, this goes through `NATO_leave` so its NATO state is cleaned up. If the country leads the faction, the faction is dismantled, unless it is protected. |
| `cwic_dismantle_faction = yes` | Dismantles the faction, but only if the country leads it and it isn't protected. |
| `NATO_dissolve = yes` | The only way to end NATO on purpose. It is logged. |

## Protected factions

NATO and the Warsaw Pact are protected. They can't be dissolved by accident from a random focus or event.

Only the US can lead NATO. Another member takes over only if the US capitulates, becomes a subject or leaves NATO.

## Adding a country to a faction

Check `is_in_faction = no` on the target first. Otherwise you pull it out of its current faction, and if it led that faction, the whole faction is gone.

```
if = {
	limit = { TAG = { is_in_faction = no } }
	add_to_faction = TAG
}
```

For coalitions, use `coalition_add_member`. Coalitions are rarely used (mostly for UN content).

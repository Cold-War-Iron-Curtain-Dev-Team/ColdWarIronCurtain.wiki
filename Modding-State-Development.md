# State Development

Code: `common/scripted_effects/CWIC_state_development.txt`, `common/state_category/`

## Size

There are 8 state categories, from `pastoral` (2 building slots) up to `megalopolis` (36). Each month a state moves to the category that matches its population. Don't set state categories by hand; population decides it.

## Development

- `state_development` is a state variable from **0 to 5**.
- One dynamic modifier carries the effect of the level: **+50% building slots per level**, plus the resource penalty.

## Progress

- Progress fills each month while the existing HDI and tech gates are met.
- It is paid for by the **Development Expenditure** slider on the Finance tab. It has five levels, from *None* to *Maximum*, and costs **15 political power** to change, like the other civil sliders.
- A country only pays for what its developing states actually need, up to the slider's cap.
- Underfunding stalls progress. It doesn't reverse it.

## Scripting

Change development only through these three effects, run in state scope:

| Effect | Does |
| --- | --- |
| `cwic_development_level_up = yes` | Raises the state one development level |
| `cwic_development_level_down = yes` | Lowers the state one development level |
| `cwic_state_development_refresh = yes` | Reapplies the modifier for the state's current level |

```
123 = { cwic_development_level_up = yes }
```

Don't write to `state_development` directly or add the development modifier yourself.

## Compatibility

Anything that reads the old development system, including GUI and graphics, has to keep working. If you touch this system, check what is tied to it.

# Spheres

Code: `common/scripted_effects/CWIC_Sphere_Effects.txt`, `common/scripted_triggers/CWIC_Sphere_Triggers.txt`, `common/decisions/CWIC_Sphere_Decisions.txt`

A country's sphere is stored in the country variable `Sphere_Leader`, which holds a country id. `0` means it is in no sphere. Sphere leaders are members of their own sphere.

A sphere only marks political alignment. It is **not** a faction, a guarantee or a union.

## Add a country to a sphere

Run this in the member's scope:

```
set_temp_variable = { New_sphere_leader = USA.id }
add_to_sphere = yes
```

If the country is already in another sphere, it leaves that one first. Adding it to the sphere it's already in does nothing.

## Remove a country from its sphere

```
remove_from_sphere = yes
```

## Check membership

```
check_variable = { Sphere_Leader = USA.id }
```

## Triggers

| Trigger | True when |
| --- | --- |
| `CWIC_is_sphere_leader = yes` | The country leads a sphere |
| `CWIC_sphere_leader_with_members = yes` | The country leads a sphere that has other members |
| `CWIC_sphere_can_leave = yes` | The country is allowed to leave its sphere |
| `CWIC_sphere_route_locked = yes` | The country has the `CWIC_sphere_route_locked` flag |

Set the `CWIC_sphere_route_locked` country flag to block the player's request and leave decisions while a scripted story controls that country's sphere.

## Rules

- Never set `Sphere_Leader` or `sphere_tag_list` by hand. Always use the effects above.
- Players can ask a sphere leader to take them in, or leave their sphere, through the **Sphere Alignment** decisions. The leader has to accept a request. *(Subject to change.)*

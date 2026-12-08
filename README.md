# JCampaigns

The game side of the sci-fi RPG Jerv runs in JBrain2: the **setup**, meaning settings, world
canon, plot outlines and pre-made characters. Ongoing campaigns are not kept here; they live on
the box. No code lives here either. JBrain2 (`docs/plans/SCIFI_RPG_PLAN.md`) holds the rules
engine and the agents, and implements what this repo says. When the two disagree, JBrain2 is
fixed to match this repo, the same way the Bleepbloop lore works.

## Layout

| Path | What it holds |
|---|---|
| `settings/<id>/setting.yaml` | The setting pack JBrain2 loads: premise, ship, playbooks, factions, places, starter hooks, GM notes. |
| `settings/<id>/canon.md` | The world's source of truth, in prose. It grows as campaigns settle what is true. |
| `settings/<id>/plots/` | Plot outlines to start games from, by stage: `starter-*`, `mid-*`, `end-*`, `oneoff-*`. |
| `characters/<name>/` | Pre-made characters to add to the roster: `sheet.md` (playbook, dots, drive, flaw, voice, look) and `portrait.*`. |

## Campaigns run in three stages

- **Early:** single-session starter games, to learn the mechanics and set up the characters.
- **Mid:** multi-session games that open up the world, without a long arc.
- **End:** a 3 to 5 session arc that closes a large plot line.

One-off sessions can be played anywhere in the mid and end stages.

## Rules credit

The game's rules are based on Blades in the Dark (found at http://www.bladesinthedark.com/),
product of One Seven Design, developed and authored by John Harper, and licensed for our use
under the Creative Commons Attribution 3.0 Unported license
(http://creativecommons.org/licenses/by/3.0/). The settings here are original.

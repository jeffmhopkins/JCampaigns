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

Between games, each character takes two downtime actions (acquire, project, recover, reduce
heat, train or indulge a vice), and spends a full experience track on an action dot or a
playbook ability. The box keeps all of that: this repo holds only the starting point.

## A plot in `setting.yaml`

```yaml
plots:
  - id: synod_ledger          # unique within the pack
    kind: mid                 # mid (2-3 sessions), end (3-5) or one_off (1)
    sessions: 2
    title: The Synod's ledger
    pitch: >
      What the crew are asked to do, in two or three sentences.
    clocks:                   # the game's own clocks: 4, 6 or 8 segments
      - {name: Corvex salvage fleet arrives, segments: 8}
    thread:                   # mid: the thread it opens; end: the thread it closes; one_off: none
      name: The Graveyard wakes
      pitch: The long story this belongs to.
```

A thread's clock always has 12 segments and belongs to the campaign, so the pack names the
thread but gives no size. A pack may not use YAML anchors or aliases.

## Rules credit

The game's rules are based on Blades in the Dark (found at http://www.bladesinthedark.com/),
product of One Seven Design, developed and authored by John Harper, and licensed for our use
under the Creative Commons Attribution 3.0 Unported license
(http://creativecommons.org/licenses/by/3.0/). The settings here are original.

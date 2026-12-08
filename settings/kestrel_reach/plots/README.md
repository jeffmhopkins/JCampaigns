# Plots for Kestrel Reach

Setup only: plot outlines the GM can start a game from, one file each, by stage. `starter-*` for the early stage (one session), `mid-*` for a few sessions, `end-*` for a 3 to 5 session arc, and `oneoff-*` for a quick session anywhere in the mid and end stages. What happens when a plot is played stays on the box, not here.

| Stage | Plot | Sessions | Thread |
|---|---|---|---|
| early | [The Lantern job](starter-ninth-lantern.md) | 1 | none |
| early | [Strike day](starter-dock-strike.md) | 1 | none |
| early | [Running the gate](starter-toll-run.md) | 1 | none |
| mid | [The Synod's ledger](mid-synod-ledger.md) | 2 | opens *The Graveyard wakes* |
| mid | [The toll road](mid-toll-road.md) | 3 | opens *Corvex closes the belt* |
| end | [The old channels](end-old-channels.md) | 4 | closes *The Graveyard wakes* |
| end | [The last toll](end-last-toll.md) | 3 | closes *Corvex closes the belt* |
| one-off | [Live cargo](oneoff-live-cargo.md) | 1 | none |
| one-off | [Halvard card night](oneoff-card-night.md) | 1 | none |

Each outline matches an entry in `../setting.yaml` (`starter_hooks` or `plots`), which is what
JBrain2 loads. When you change one, change the other in the same commit.

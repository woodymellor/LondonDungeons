# LondonDungeons — Working Game Design

## Purpose
A solo dark-fantasy RPG played across real London, making Knowledge of London navigation and point revision part of the game. One human may control a party. The companion app handles rules and bookkeeping; Google Earth Pro provides the physical battlefield.

## Exploration
- Arterial roads relative to the local area act as corridors; side streets act as rooms.
- Knowledge points are interactive features (loot, potions, exits and other discoveries). Their markers are visible from the start, but contents are hidden until investigated.
- Player manually judges visibility. Generate room/corridor contents when revealed rather than pre-placing known enemies. Ker Nethalas-inspired tension and wandering encounters are candidates.
- Navigate real streets legally; no interiors required.
- Existing Google Earth Pro 5 m grid and movable PNG placemarks provide a manual tactical board. No automatic map or LOS integration required initially.

## Adventure structures
Two proposed modes: clear a postcode district as a nonlinear domain with an overseer; or use a four-question Knowledge appearance as four chapters, navigating between question endpoints via intermediate points, optional detours and encounters. Mini-bosses and a final boss are proposed for the latter.

## Characters and combat
Riftbreakers 2e is the principal mechanical inspiration. Rename Hearts to Ways (agreed working terminology). A Way is a collection of related abilities, not a fixed class. Characters may combine Ways.
- Twelve Ways: Arcane, Arrow, Bastion, Blade, Death, Devastation, Elemental, Might, Restoration, Ritual, Shadow, Time.
- Source baseline: 12-slot loadout, maximum three copies per ability, five-card hand, 10 Aether per round. Combat, Prime and utility abilities differ in availability; Prime abilities have special successful-use restrictions.
- Source monster action tables and targeting/movement rules are candidates for solo enemy AI.
- Demeo-style positioning and party synergy; Slay the Spire-inspired card presentation. Party size, movement allowances and grid range conversion remain undecided.
- Keep original source values until deliberate balancing. Current cards retain abstract zone ranges.

## Implementation
The separate LondonDungeons repository inherits Iron Journal's journal, campaign and encounter infrastructure. Card data is independent of UI and combat logic. The Cards viewer is implemented; playable decks, Riftbreakers combat and procedural exploration are not yet implemented. See CURRENTSTATE.MD and ROADMAP.MD.

## Narrative
Mythos is an optional system-independent narrative framework retained in MYTHOS.MD, not a requirement for initial tactical gameplay.

## Sources and attribution
Riftbreakers 2e by Alex T. Blackoath (ability pages 16–51); Ker Nethalas for procedural exploration and loot; Demeo, Slay the Spire and Iron Journal as influences. Preserve inherited licensing and use original mechanical summaries and visual designs. All unimplemented procedures above are design direction, not final rules.

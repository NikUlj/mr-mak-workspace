# Decisions

Record agreed choices here with their date and reason. Keep experiments and
suggestions in the prototype notes until they are accepted. When a choice
changes, retain the earlier entry and link it to the replacement.

## Confirmed game direction

### D-001: Roguelike / roguelite structure

**Agreed: 23 October 2026 | Source: owner's project brief**

The game will be a roguelike / roguelite. The exact distinction, run structure,
and treatment of persistent progression remain undecided.

### D-002: Armored Core gameplay inspiration

**Agreed: 23 October 2026 | Source: owner's project brief**

The Armored Core series is the gameplay inspiration. This establishes the
reference direction; it does not yet select particular mechanics, controls,
customization systems, or content requirements.

## Project and process agreements

### D-003: Prototype before continuing research

**Recorded: 23 October 2026 | Source: owner's instruction and the prior research discussion**

Create and evaluate prototypes before continuing the research. Use the
observations to inform later production estimates and decisions.

### D-004: A separate Mech Prototype brief and wiki

**Agreed: 23 October 2026 | Source: owner's instruction**

Keep this project under the Game category in its own card, holding the
prototype, generated assets, and decisions. Do not use the game concept from
Project Playground. Start with D-001 and D-002 as the only confirmed game
direction.

### D-005: Visual project pages with editable working records

**Agreed: 23 October 2026 | Source: owner's approval of the layout revision**

Use HTML for Overview and Prototype, taking the Dream Game project's visual
organization as a reference. Keep Assets as the directly editable gallery and
Decisions as Markdown. Use the shared Workspace styling and support both
light and dark themes. This presentation choice does not establish the game's
art direction.

### D-006: Keep AC_Game as the external prototype source

**Agreed: 23 October 2026 | Source: owner's approval and project location**

Keep the current Unity project at `F:\Unity Projects\AC_Game` as the single
authoritative working copy, referenced from this card. Workspace holds the
wiki, generated working assets, decisions, and review evidence. The local
`projects/mech-prototype/prototype/` folder is a pointer, not a second game
project. Do not move the Unity folder or create a junction into Workspace.

The October review identified Unity 6000.5.2f1 and the Prototype Map scene.
Use the existing implementation as the starting point. Its controls and
systems do not settle the final game design.
Catalogue existing assets by their Unity paths; record a generated asset's
chosen source revision and runtime import location when it is integrated.

### D-007: A dedicated Prototype Player Mech card

**Agreed: 23 October 2026 | Source: owner's instruction in the card-organization discussion**

Create a separate **Prototype Player Mech** card for the first player mech's
references, concept rounds, model revisions, and review history. Keep related
iterations on that card, following the Arachne Character Lab example. It remains
an asset task within Mech Prototype, with a link from the game's
[Assets catalogue](#/mech-prototype/2).

This refines D-004's organization: the game card remains the main wiki and asset
catalogue; this substantial asset-development task has its own linked card.
The authoritative Unity project remains unchanged under D-006. The selected
model revision and actual import location will be recorded when available.

Open [Prototype Player Mech](#/prototype-player-mech/0). Its Workspace card ID is
`prototype-player-mech`.

### D-008 · Track references on each mech design

**Agreed 11 November 2026.** Keep a record of what informed each new mech so a future revision can return to the same source. On its design tab, link the specific references, name the features they informed and identify any earlier image supplied for an edit or new view. The occult branch uses its own card for the shared movement and four-weapon layout, original lore, artwork and reference records. [Occult Ritual Mechs](#/occult-ritual-mechs/0)

## Prototype engineering decisions

### D-009 · Enemy attack timing and behavior selection

**Agreed 21 November 2026.** The first ranged opponent uses a C# state machine for wind-up, firing and recovery. The playtest asks whether the player can read the cue and dodge one shot. Keeping the timing in one component makes that test easy to repeat. The enemy can request an attack, observe its completion and cancel it on death. A separate encounter controller owns win, loss and retry.

**Agreed 2 December 2026.** Start with a grounded enemy. Use Unity Behavior to choose a shot, a short lateral move to regain sight, or a wait when both sides are blocked. A NavMesh agent moves it to a reachable firing angle. Once the cue begins, the existing attack component finishes the committed shot even if the player reaches cover. Compare the mobile opponent with the stationary one in the same arena. [Step 5 and playtest criteria](#/mech-prototype/5)

### D-010 · Prioritize keyboard and mouse

**Agreed 22 November 2026.** Develop and test the first repeatable duel with keyboard and mouse so the team has one control scheme on which to judge movement and aim. Keep the existing gamepad bindings and use shared gameplay actions such as Move, Look, Jump, Dash and Attack.

**Updated 30 November 2026.** Keep keyboard and mouse as the development and playtest priority for the upcoming movement experiments. Defer dedicated gamepad tuning and playtesting to a later milestone. Use shared input actions for new mechanics so they can support gamepad bindings when that pass begins. [Code plan and playtest criteria](#/mech-prototype/5)

### D-011 · Resolve player aim after the camera moves

**Agreed 24 November 2026.** A shot fired as a target crosses the ring must use the camera pose the player sees that frame. Sample Attack during `Update`. Wire the player camera’s Cinemachine Brain Updated event to a single player callback. That callback refreshes target selection, then passes the resulting aim point to the weapon when a shot is due. Movement and projectile travel keep their own updates. HUD listeners react to changes in health and lock. [Code plan and playtest criteria](#/mech-prototype/5)

### D-012 · Choose direct or predictive aim per shooter

**Agreed 25 November 2026.** The player and enemy types share the same aim calculation. A shooter can aim at the current hitbox center or lead its measured movement. The player starts with predictive locked fire. The stationary opponent starts with direct aim and exposes both modes in the Inspector. It commits when the cue begins, so the player can change course before impact. Compare both modes against the same strafe before tuning the attack. [Coding plan](#/mech-prototype/5)

### D-013 · Defer grenade launcher prototyping

**Agreed 30 November 2026.** Finish the first repeatable duel with straight rounds. Revisit the grenade launcher, its trajectory and its aim controls when it has a dedicated playtest. [Playtest observations](#/mech-prototype/1) · [Code plan](#/mech-prototype/5)

### D-014 · Share energy between dash and flight

**Agreed 2 December 2026.** Use one boost pool to make climbing and dodging compete for the same energy. The pool recharges after a pause and takes longer to start if emptied. Keep capacity, costs and recharge as Inspector settings for the first playtest. This supersedes the proposed dash cooldown and per-flight thrust allowance. [Code plan](#/mech-prototype/5) · [AC6 reference](https://www.bandainamcoent.com/news/armored-core-vi-fires-of-rubicon-patch-notes-v-1-07)

After the first hands-on pass, the owner requested that any positive energy allow a full dash. Dashing below its listed cost spends the rest of the bar and triggers the longer recovery delay.

## Future entries

For each new agreement, add a stable decision ID, date, choice, reason, and
links to supporting prototype or asset evidence. Mark any superseded choice
and identify its replacement. Unanswered questions remain on the
[Overview](overview.html).

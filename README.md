# Venti Damage Lab

**Open it here: <https://bolasaur.github.io/Venti-Damage-Lab/>**

A team builder and damage calculator for main-DPS Venti in Genshin Impact.
Build a team around him, write out his rotation, and see how much damage
every character does: per rotation, per second, and hit by hit.

Everything runs in your browser. There's nothing to install and no account
to make.

## The team

Venti is always in slot 1. Fill the other three slots with any of:

Nicole · Durin · Prune · Bennett · Faruzan · Fischl · Mona · Albedo

Slot order matters. It decides who plays when in the rotation, and so how
much of each buff actually reaches each teammate.

## Pages

**Team Overview** (home): DPS, total rotation damage, rotation length and team
cost, plus how much of the damage each character does.

**Edit Characters**: each character's level, constellations, weapon and
refinement, artifact set and stats. You can save up to 8 artifact loadouts per
character and switch between them.

**Edit Rotation**: Venti's rotation, how long each character stays on-field
(which sets the rotation length), and the enemy you're hitting.

**Damage Stats**: every damage source broken down, with a log of each hit and
the buffs active on it. Use it to see *why* a number is what it is.

**Cost Scamming**: finds the strongest team you can build under a cost limit
(see below).

## Writing Venti's rotation

| Write | Means |
|---|---|
| `e` | Elemental Skill. Your first `e` is the activation: Venti's 4-piece bonus and Prune's Hex switch on after it. |
| `q` | Burst. At least one per rotation. |
| `n1` … `n6` | A normal-attack string up to that hit. `n5` means N1 through N5. |
| `d` | Dash. Deals no damage; it's just there so the rotation reads naturally. |

Spaces don't matter: `eq n5d n2e` and `eqn5dn2e` are the same rotation.

## Team cost and Cost Scamming

Every team has a **cost**, a rough measure of how much pulling it takes:

- Venti, Nicole, Durin and Albedo cost **1** each just to bring.
- Each of their constellations costs **1** more (Albedo's C1 is free).
- Limited 5-star weapons cost **1 per refinement**, so an R3 costs 3.
- Everyone else, and every 4-star, 3-star or free weapon, costs nothing.

**Cost Scamming** takes a cost limit and searches weapons, refinements,
constellations, artifact sets and slot order for the highest-DPS team that
fits. Its settings:

- **Total cost**: the limit to stay under.
- **Artifact investment**: how good to assume everyone's artifacts are (Low,
  Medium, High, KQM standard, or your own).
- **F2P**: only cheap weapons and C0 standard characters.
- **4-star constellation level**: what constellation to assume for the
  4-stars (C0, C2, C6, or your own).
- **Bennett absorption**: whether Bennett is allowed to be the one who gives
  Venti's burst a Pyro element.

When it finishes, **Apply this team** loads the result into Edit Characters.

## Good to know

- Your build is saved in your browser and will be there next time you open
  the page. To start over from the defaults, add `?reset` to the address:
  <https://bolasaur.github.io/Venti-Damage-Lab/?reset>
- Swirl is the only elemental reaction counted. Vaporize, Melt and the rest
  depend too much on ping and frame rate to model reliably.
- Big Cost Scamming searches can take a little while. The page uses every
  CPU core and stays usable while it runs.

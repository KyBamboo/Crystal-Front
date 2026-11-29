# 💎 Crystal Front

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Build a base, harvest crystal, and beat enemy commanders that learn from every match you play.**
A 3D real-time strategy game. Every enemy commander is a small neural network. It keeps training on your matches and picks game plans based on what has beaten you before.

![Your battle tanks and artillery, selected with health bars showing, trading fire with red raiders at the edge of the fog](docs/battle.png)

## Quick start

1. Download **`Crystal_Front.html`**.
2. Open it in Chrome, Edge or Firefox on a desktop or laptop.
3. Click **Start Mission** for a one-on-one against a learning AI. Click **Skirmish** to set up a 2–4 player match.

You don't install anything and you don't need internet. It's one self-contained file (about 0.9 MB) that makes no network requests, so it works offline. You need a mouse and keyboard; there are no touch or gamepad controls.

## How it plays

You start with a Construction Yard, a Power Plant, a Refinery with one Harvester, four riflemen and $2,500. Harvesters drive to the crystal fields, fill up, and unload at a refinery. That's your income. Crystal grows back slowly.

Build from the sidebar on the right. Click a structure, wait for **READY**, click it again, then place it near your base (green squares mean it fits). Units queue in the sidebar and roll out of the Barracks or War Factory to the rally point.

Units look out for each other. If a teammate within 18 m comes under attack, idle units go after the attacker (up to 26 m out) and then return to their post. Idle units also step aside when a teammate needs to get past, which matters in tight lanes between buildings and at refinery docks.

Everything except the Construction Yard and Power Plants draws power. If you use more than you make, production slows down and Gun Turrets stop firing. Destroy every enemy structure to win.

![Your base four minutes in: Construction Yard, power plants, two refineries, barracks and war factory, with harvesters working the crystal field](docs/base.png)

### Structures

| Structure | Cost | Power | Needs | Notes |
|---|---|---|---|---|
| Construction Yard | — | +15 | — | Builds structures. You start with one. Lose it and you can't build. |
| Power Plant | $300 | +100 | — | |
| Refinery | $1,600 | −40 | Power Plant | Comes with a free Harvester |
| Barracks | $400 | −20 | Power Plant | Trains infantry |
| War Factory | $1,800 | −30 | Refinery | Builds vehicles |
| Gun Turret | $600 | −25 | Barracks | Base defence. Goes quiet on low power. |

Select one of your structures to **Repair** it (costs credits as it heals) or **Sell** it (half its value back, less any damage).

### Units

| Unit | Cost | From | Good against | Struggles against |
|---|---|---|---|---|
| Rifleman | $100 | Barracks | Infantry | Vehicles, structures |
| Rocket Soldier | $300 | Barracks | Vehicles, structures | Infantry |
| Raider | $350 | War Factory | Infantry. Fast, good for raids. | Tanks, turrets |
| Battle Tank | $800 | War Factory | Vehicles | Rocket soldiers |
| Artillery | $650 | War Factory + Barracks | Structures and groups of infantry, from long range | Anything that gets close |
| Harvester | $1,200 | War Factory | Unarmed, heavily armored. Carries 500 crystal a trip. | Rocket soldiers, tanks |

## The enemy commanders

Each AI commander is a neural network with about 8,000 weights.

- **What it sees.** Every 2.5 seconds it reads 36 numbers about the match: its credits, income and power, both armies broken down by unit type, enemy turrets and harvesters, threats near its base, where the armies are, both headquarters' health, and the clock. It also reads which game plan it's running.
- **What it decides.** It picks one of 16 orders: build any structure, train any unit, assault your base, raid your harvesters, hunt your army, defend, or hold and save. Two hidden layers of 64 feed a policy head (odds for each order) and a value head (how it thinks the match is going).
- **How it was trained.** First it imitated scripted commanders over 600 simulated matches. Then it trained with actor-critic reinforcement learning over 2,500 more, including 3- and 4-player free-for-alls.
- **How it keeps learning.** During your match it updates itself about once a minute. When the match ends it replays the whole match for four rounds of PPO. It's rewarded for the value it destroys minus the value it loses, a little for harvesting, and a lot for winning.

Press **B**, or click a commander in the bottom-right corner, to watch its network think: its inputs, both hidden layers, the odds on each order, and what it expects. Heads-up: the panel shows its plan, so it's a spoiler.

![The AI brain panel: input features on the left, both hidden layers as activation grids, order probabilities with the chosen order highlighted, and the value head saying it expects to win](docs/brain.png)

### Game plans

Every commander runs one plan per match. Plans are hard limits, not hints, and the network learned how to play each one.

| Plan | Plays like |
|---|---|
| Adaptive | No limits. The network's own mix. |
| Blitz raids | Riflemen and raiders, early raids on your harvesters. No turrets, tanks, rockets or artillery. |
| Armored push | Tanks and artillery only |
| Infantry swarm | Riflemen, rocket soldiers and artillery |
| Fortress & artillery | Builds at least two turrets and holds until 4:00 before attacking. Tanks, rockets and artillery. |
| Economic boom | Won't attack until it has two refineries and four harvesters (or 7:00), then anything goes |

On **Auto**, the commander picks its plan by Thompson sampling over each plan's record against you. Plans that beat you get picked more and losing plans less, but it keeps trying the others.

The network, its record against you and its plan records are saved in your browser. In **About** you can train it further against bots (25, 100 or 400 games), export or import the brain as a JSON file, or reset it to the pretrained version.

## Skirmish

![Skirmish setup for Four Corners with four players: you in blue, a learning network in red, a scripted bot on Armored push in green, and a learning network on Fortress & artillery in yellow](docs/skirmish.png)

| Map | Players | Layout |
|---|---|---|
| River Crossing | 2 | Two bases split by a winding river with three fords |
| Four Corners | 2–4 | Four quadrants divided by rivers, with a rich crystal field in the open centre |

For each player slot pick a **color** (8 to choose from), who plays it (**You**, **Neural net – learning**, **Neural net – frozen** or **Scripted bot**) and a **plan** (Auto or any of the six). Only one slot can be You. With no You slot, the match becomes a spectator match.

It's a free-for-all. The last commander with structures standing wins, and your match ends if you're eliminated. Each AI fights one opponent at a time: whoever has hurt it most recently, otherwise the nearest.

| Difficulty | AI income | AI attacks |
|---|---|---|
| Recruit | −25% | Not for the first 6 minutes. The network also plays a little looser. |
| Veteran | Normal | Not for the first 3½ minutes |
| Elite | +25% | From 1½ minutes |

The same **map seed** always gives the same map.

![A four-player match on Four Corners from above: four river arms, the central crystal field, and the commander list in the sidebar](docs/four-corners.png)

## After the match

The debrief shows every player's result, credits harvested, units built and lost, structures lost and value destroyed. It also shows what the network learned: how many updates it made, how often its preferred order changed in the situations it saw, the plan each AI ran and that plan's record against you.

![Debrief after a 14-minute match: the per-player table, and the network's learning summary with its plan and record](docs/debrief.png)

## Controls

### Mouse

| Input | Does |
|---|---|
| Left-click / drag | Select units. Double-click selects every unit of that type on screen. |
| Right-click | Move · attack (on an enemy) · harvest (harvesters on crystal) · unload (harvesters on a refinery) · set the rally point (with a Barracks or War Factory selected) |
| Ctrl + right-click | Attack-move |
| Right-drag | Pan |
| Middle-drag | Rotate and tilt |
| Wheel | Zoom |
| Radar | Click or drag to move the camera. Right-click to send the selected units. |
| Sidebar | Click to build or train. **Shift**-click queues 5 units. Right-click cancels. |

### Keyboard

| Key | Does |
|---|---|
| F, then left-click | Attack-move |
| X | Stop |
| H | Select all harvesters |
| G | Centre on the selection |
| Ctrl + 1–9 / 1–9 | Assign / select a group (tap twice to jump to it) |
| W A S D / arrows | Pan (screen edges pan too) |
| Q / E | Rotate the camera |
| Space | Jump to your base |
| Alt (hold) | Health bars on damaged units |
| B | AI brain panel |
| + / − | Game speed, 1× to 4× |
| P | Pause |
| Esc | Cancel · deselect · menu |

## Good to know

- **Your AI brain and settings are saved in the browser**, on this computer, in this browser. Clearing site data resets the network to its pretrained state. Some embedded preview windows block saving; open the file directly in a browser tab.
- **Sound** starts after your first click (browsers require it). The announcer uses your system's speech engine, so it sounds different on Windows, macOS and Linux. Turn it off with **Voice** in the sidebar.
- **If it feels slow,** turn off **Shadows** in Settings.
- **Built with** [three.js](https://threejs.org), bundled inside the file. Everything else is generated in code: the units, buildings, terrain, sounds and the AI.
- The names, factions and art are original. It's inspired by the 90s console real-time strategy games.

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it, as long as the copyright notice stays with it. Includes three.js, © three.js authors, MIT.

# Cinder & Tide

A browser strategy game where every capture is a real-time duel. Fire (Cinder) and sea (Tide) armies of 12 units take turns moving on a 9 by 7 board. When a unit moves onto an enemy, the two fight it out in an arena, and wounds carry over to the board.

Open `index.html` in any modern browser. No build step and no dependencies.

## Rules

- Move one unit per turn. Ground units walk around others. Flyers and leaders go anywhere in range.
- Fighting on your own colour gives +25% damage. The 3 middle columns change colour as the tide rises and falls each round.
- Hold all 3 wellsprings at the start of 2 of your turns in a row, or destroy every enemy, to win. Wellsprings heal 15 health a round.
- Each leader has 3 one-time spells: Mend (full heal), Blink (teleport a unit) and Surge (push the tide 3 steps).

## Controls

| Who | Move | Attack | Special |
| --- | --- | --- | --- |
| Cinder (2 players) | W A S D | F | G |
| Tide (2 players) | Arrow keys | Enter | Full stop |
| Against the CPU | Either set | Space, F or Enter | E, Q, G or full stop |
| Touch | Drag on the left half | Lower right button | Upper right button |

You attack in the direction you last moved. Fights have a 45 second limit; if time runs out the defender keeps the square.

## Units

| Unit (Cinder / Tide) | Board move | Arena attack | Special |
| --- | --- | --- | --- |
| Pyre Warden / Tidecaller | Glides 3 | Rapid bolts, casts spells | Nova: ring of 10 bolts |
| Spark / Reef Sprite | Walks 3 | Quick close-range blade | Flicker: teleport and dodge |
| Kiln Golem / Shell Titan | Walks 2 | Ground slam around itself | Bulwark: block and reflect |
| Ashwing / Gullrider | Flies 5 | Light, fast bolts | Gale: fan of 5 bolts |
| Flare Slinger / Pearl Slinger | Walks 3 | Heavy, slow shots | Mine: explodes on contact |
| Ember Hound / Moray | Walks 4 | Straight-line lunge | Frenzy: speed and attack rate |

Cinder units deal 10% more damage and their hits burn. Tide units have 10% more health and their hits slow.

## In the arena

- Dashed circles erupt after a second. Cinder ground burns; Tide ground throws you back.
- Orbs in the centre give healing, power or haste.
- The winner of a fight gains a rank, up to 3: +10% damage and +10 health each.

## Gauntlet

Pick any of the 12 fighters and duel all six rivals in a row, with some healing between fights. Your best run is saved in the browser.

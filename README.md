# Cinder & Tide

A browser strategy game where every capture is a real-time duel. Fire (Cinder) and sea (Tide) armies of 12 units take turns moving on a 9 by 7 board. When a unit moves onto an enemy, the two fight it out in an arena, and wounds carry over to the board.

Open `index.html` in any modern browser. No build step and no dependencies.

## Rules

- Move one unit per turn. Ground units walk around others. Flyers and leaders go anywhere in range.
- Fighting on your own colour gives +25% damage. The 3 middle columns change colour as the tide rises and falls each round.
- Start your turn holding all 3 wellsprings, or destroy every enemy, to win. Wellsprings heal 15 health a round.
- Each leader has 3 one-time spells: Mend (full heal), Blink (teleport a unit) and Surge (push the tide 3 steps).

## Controls

| Who | Move | Attack |
| --- | --- | --- |
| Cinder (2 players) | W A S D | F |
| Tide (2 players) | Arrow keys | Enter |
| Against the CPU | Either set | Space, F or Enter |
| Touch | Drag on the left half | Hold the right half |

You attack in the direction you last moved. Fights have a 45 second limit; if time runs out the defender keeps the square.

## Units

| Unit (Cinder / Tide) | Board move | Arena attack |
| --- | --- | --- |
| Pyre Warden / Tidecaller | Glides 3 | Rapid bolts, casts spells |
| Spark / Reef Sprite | Walks 3 | Quick close-range blade |
| Kiln Golem / Shell Titan | Walks 2 | Ground slam around itself |
| Ashwing / Gullrider | Flies 5 | Light, fast bolts |
| Flare Slinger / Pearl Slinger | Walks 3 | Heavy, slow shots |
| Ember Hound / Moray | Walks 4 | Straight-line lunge |

Cinder units deal 10% more damage. Tide units have 10% more health.

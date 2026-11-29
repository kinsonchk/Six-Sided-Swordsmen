# About
_Six-Sided Swordsmen_ is a 2D hex-grid, 2-player turn-based strategy game, inspired by Civilization (https://en.wikipedia.org/wiki/Civilization).

This was a 7-person team project for a Software Engineering course. We built the game over one semester with the Unity game engine (https://unity.com/).

Check out the game and play it here: https://play.unity.com/en/games/e155640e-efac-470c-8639-4a6449ec8322/six-sided-swordsmen
<img width="1920" height="1121" alt="螢幕截圖 2026-11-29 凌晨1 35 18" src="https://github.com/user-attachments/assets/6d83114f-4617-4feb-9707-245f2f6783ad" />


# How to play
## Game setup
The game starts with a setup phase in which each player takes turns placing units on the hex grid. Each unit costs a certain amount of gold to place.
<img width="1920" height="1080" alt="螢幕截圖 2026-11-29 凌晨1 36 58" src="https://github.com/user-attachments/assets/2a39e2a7-d09f-4d1d-8064-29351af15af6" />


## Main game
Once the setup is done, the game begins. Each player controls their units, which can move across the map and attack enemy units. Some grids are obstacles and cannot be moved into. The goal is to defeat the opponent's forces.

There are four types of units in the game, each with the following properties:
|                 | Archer | Knight | Spearman | Swordsman
| --------------- | ------ | ------ | -------- | --------- |
| Attack strength | 4 | 8 | 3 | 5 |
| Range | 3 | 1 | 1 | 1 |
| Number of moves | 3 | 5 | 3 | 3 |
| HP | 9 | 20 | 12 | 14 |

<img width="1920" height="1080" alt="螢幕截圖 2026-11-29 凌晨1 38 41" src="https://github.com/user-attachments/assets/cadf94b2-ab8f-4377-9e56-ceaae3744dd2" />

There is a fog of war feature implemented in the game, meaning you cannot see your opponent's units unless they are close to yours. As this is a turn-based game, it does not use networking, so it is to be played on one computer. At each turn, you must pass the computer to your opponent and step away to avoid cheating. The same is to be done for your opponent.


## In-game tutorial
There is a built-in tutorial on the home screen of the game for reference.
<img width="1920" height="1080" alt="螢幕截圖 2026-11-29 凌晨1 36 18" src="https://github.com/user-attachments/assets/66772228-452a-4931-85da-67d3185cba9e" />

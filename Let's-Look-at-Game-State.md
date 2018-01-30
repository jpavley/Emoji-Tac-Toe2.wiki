There are several states to the game that need to be modeled. My goal is to separate the UI from these states so that the same "game engine" can power different versions of Emoji Tac Toe. For example the Apple Watch and iOS versions share the same Tic Tac Toe backend but implement different game logic tangled within their View Controllers.

## Emoji Tac Toe is actually 5 games

1. Single Player Game with AI (iOS Game)
2. Single Player Game with AI and Battle Mode (iOS Game)
3. Single Player "Instant Game" with AI only (Apple Watch Game)
4. Two Player Game with (iOS Game)
5. Two Player Game with Battle Mode (iOS Game)

The original implementation mixed up all the games and states. This document fixes it.

## Game 1: Single Player with AI

States

| State | Logic |
| Player 1 Turn | Game board updated, status set, Cheat Button enabled |
| AI Turn | Game board updated, status set, Cheat button disabled |
| Game Over | Game board updated, winning vector highlighted, status set, cheat button disabled, alert displayed |


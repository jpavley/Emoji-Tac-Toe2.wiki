There are several states to the game that need to be modeled. My goal is to separate the UI from these states so that the same "game engine" can power different versions of Emoji Tac Toe. For example the Apple Watch and iOS versions share the same Tic Tac Toe backend but implement different game logic tangled within their View Controllers.

## Emoji Tac Toe is actually 5 games

1. Single Player Game with AI
2. Single Player Game with AI and Cheat Button
3. Single Player "Instant Game" with AI only
4. Two Player Game
5. Two Player Game with Cheat Button

The original implementation mixed up all the games and states. This document fixes it.

## Game 1: Single Player with AI

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set |
| AI Turn | Game board updated, status set |
| Game Over | Game board updated, winning vector highlighted, status set, alert displayed |

### Player vs AI round

- User hits new game, play again, or shakes the phone.
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn
- If player touches a cell, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated, alert displayed
  - When alert is pressed go to (A)

## Game 2: Single Player with AI and Cheat Button

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set, cheat button enabled |
| AI Turn | Game board updated, status set, cheat button disabled |
| Game Over | Game board updated, winning vector highlighted, status set, cheat button disabled, alert displayed |

### Player vs AI with cheat button round

- User hits new game, play again, or shakes the phone.
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn, cheat button is enabled.
- If player touches a cell, game board is updated and round is over.
- If player touches the cheat button, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated, cheat button disabled
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated, cheat button disabled, alert displayed
  - When alert is pressed go to (A)

## Game 3: Single Player "Instant Game" with AI only

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set |
| AI Turn | Game board updated, status set |
| Game Over | Game board updated, winning vector highlighted, status set, ready to start new game with touch |

### Single Player "Instant Game" with AI round

- User hits new game, play again, or shakes the phone.
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn
- If player touches a cell, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated
  - When any cell is touched go to (A)


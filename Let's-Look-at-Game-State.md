There are several states to the game that need to be modeled. My goal is to separate the UI from these states so that the same "game engine" can power different versions of Emoji Tac Toe. For example the Apple Watch and iOS versions share the same Tic Tac Toe backend but implement different game logic tangled within their View Controllers.

## Emoji Tac Toe is actually 5 games

1. Single Player Game vs AI
2. Single Player Game vs AI and Cheat Button
3. Single Player "Instant Game" vs AI only
4. Two Player Game
5. Two Player Game with Cheat Button

The original implementation mixed up all the games and states. This document fixes it.

## Game Structure

- A game is broken into a series of rounds. 
- Each round is a turn that belongs to either a player or the AI.
- A round is executed by tapping a cell on the game board or by tapping the cheat button.
- A game is over when a win, draw, or "no way to win" is detected.

## Game 1: Single Player vs AI

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set |
| AI Turn | Game board updated, status set |
| Game Over | Game board updated, winning vector highlighted, status set, alert displayed |

### Player vs AI round

- User hits new game, play again, or shakes the phone with Single Player and AI enabled.
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn
- If player touches a cell, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated, alert displayed
  - When alert is pressed go to (A)

## Game 2: Single Player va AI and Cheat Button

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set, cheat button enabled |
| AI Turn | Game board updated, status set, cheat button disabled |
| Game Over | Game board updated, winning vector highlighted, status set, cheat button disabled, alert displayed |

### Single Player vs AI and Cheat Button round

- User hits new game, play again, or shakes the phone with Single Player, AI, and Cheat enabled.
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

## Game 3: Single Player "Instant Game" vs AI

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set |
| AI Turn | Game board updated, status set |
| Game Over | Game board updated, winning vector highlighted, status set, ready to start new game with touch |

### Single Player "Instant Game" vs AI round

- User hits new game, play again, or shakes the phone with Single Player Instant Game Enabled
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn
- If player touches a cell, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated
  - When any cell is touched go to (A)

## Game 4: Two Player Game

| State | UI |
| ----- | ----- |
| Player 1 Turn | Game board updated, status set |
| Player 2 Turn | Game board updated, status set |
| Game Over | Game board updated, winning vector highlighted, status set, alert displayed |

### Two Player Game round

- User new game, play again, or shakes the phone with Two Player Game enabled
- (A) Game board is clear and round variables are reset.
- (B) Status is updated to reflect player one's turn
- If player touches a cell, game board is updated and round is over.
- If round is over, board is searched for game over (a win, draw, or impossibility of either).
- If game is not over, score is updated, game cells are updated
  - AI becomes active player, AI updates game board and round is over
  - score is updated, game cells are updated, go to (B)
- If game is over, score is updated, game cells are updated, alert displayed
  - When alert is pressed go to (A)


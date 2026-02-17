# Software Requirements
This document contains both functional and non-functional requirements for an online Hangman game.

The game operates by matching two players in an online session. One player selects a word, and the other player attempts to guess it by suggesting letters. The guessing player has five lives. Each incorrect letter guess reduces one life. If the player makes five incorrect guesses, they lose the round, and the turn switches to the other player.
The game includes a visual representation of the hangman that is progressively completed as incorrect guesses are made. The system also keeps track of all letters already guessed by the player.

Each match must last a maximum of five minutes, with each player having two minutes and thirty seconds to guess the word during their turn.

## Functional Requirements

| ID   | Requirement                                                                                      |
| ---- | ------------------------------------------------------------------------------------------------ |
| FR01 | The system must provide visual feedback to the player for correct and incorrect guesses.         |
| FR02 | The system must allow a player to choose a word between 4 and 20 letters.                        |
| FR03 | The system must assign five lives to the guessing player.                                        |
| FR04 | The system must end the round when the player reaches zero lives.                                |
| FR05 | The system must display a visual hangman representation that updates after each incorrect guess. |
| FR06 | The system must keep track of letters already guessed and display them to the player.            |
| FR07 | The system must support multiplayer matches between two online players.                          |
| FR08 | The system must include a ranking system showing players with the highest number of wins.        |
| FR09 | The system must end the player’s turn to guess the word after 2 minutes and 30 seconds.          |
| FR10 | The system must enforce a maximum match duration of five minutes.                                |

## Non-functional Requirements

| ID    | Requirement                                                                                                                                         |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR01 | The system must support real-time gameplay with a maximum latency of 200 milliseconds between player actions and visual updates.                    |
| NFR02 | The system must support at least 100 concurrent online matches without performance degradation.                                                     |
| NFR03 | The system must securely store player data and ranking information using encryption.                                                                |
| NFR04 | The system must load the game session in a maximum of 3 seconds under normal network conditions.                                                    |
| NFR05 | The system must be compatible with modern web browsers (Chrome, Edge, Firefox, Safari).                                                             |
| NFR06 | The system must log match events (guesses, wins, losses, disconnects) with timestamps and player identifiers for auditing and debugging purposes.   |
| NFR07 | The system must automatically reconnect players to an ongoing match within 10 seconds after temporary connection loss, without loss of match state. |


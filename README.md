# Competitive Sudoku AI: Adversarial Search Agents

An AI player for **competitive sudoku**, a two-player game where both players fill in the same sudoku board and score points for completing rows, columns and blocks. Built as Team 32 for the Foundations of AI course at TU/e (2025/26), on the course's game framework.

The final agent uses **minimax with alpha-beta pruning and iterative deepening**, with move ordering and a hand-tuned evaluation function. In local test matches with 0.5 seconds per move it beat the course's greedy baseline **9-1** on a 6×6 board and the random baseline **6-0** on a 9×9 board.

### The game
- Players take turns placing a value in an empty square; every move must respect the normal sudoku rules.
- Players may only play next to squares they already occupy, so the game is also about territory.
- A move that leaves the sudoku unsolvable is declared **taboo**: the player scores nothing and loses the turn. Playing a known taboo move loses the game.
- Completing 1, 2 or 3 regions (row, column, block) in one move scores **1, 3 or 7 points**. The highest total wins.
- Each move must be found within a fixed time limit, so agents propose their best move so far and keep improving it.

### Tools & technologies
- Python 3.10+ (standard library only)
- Minimax with alpha-beta pruning
- Iterative deepening (anytime search)
- Monte Carlo Tree Search (UCB1)
- Constraint propagation
- Git

### Key features
- **Anytime search:** iterative deepening proposes a move immediately and replaces it with a better one at each deeper search, so the agent always has an answer when time runs out
- **Move ordering:** moves that complete regions are searched first, then moves closer to the centre, which makes alpha-beta prune far more of the tree
- **Evaluation function:** combines the score difference with the number of almost-complete regions, the points available on the next move, and mobility (the number of legal moves left)
- **Taboo awareness:** legal-move generation skips known taboo moves and squares outside the player's allowed area
- **Five A2 variants compared** before choosing the final agent:

| Agent | Approach |
|---|---|
| [`team32_A2`](team32_A2/) | **Final submission:** alpha-beta with iterative deepening, region-first move ordering and the weighted evaluation |
| [`team32_A2_heuristic`](team32_A2_heuristic/) | Plays forced moves (naked and hidden singles) at once, falls back to alpha-beta otherwise |
| [`team32_A2_hybrid`](team32_A2_hybrid/) | Forced moves plus alpha-beta, using the framework's save/load to remember good moves across turns |
| [`team32_A2_positional`](team32_A2_positional/) | Changes strategy by game phase: territory early, balance mid-game, immediate points late |
| [`team32_A2_mcts`](team32_A2_mcts/) | Monte Carlo Tree Search with UCB1 selection and short random playouts |

[`team32_A1`](team32_A1/) is the first assignment's agent, which introduced the alpha-beta search the later versions build on.

### Running it
```bash
# one game against the greedy baseline on an empty 9x9 board, 1 second per move
python simulate_game.py --first team32_A2 --second greedy_player --board boards/empty-3x3.txt --time 1

# a 10-game match, alternating who starts
python play_match.py team32_A2 greedy_player --count 10 --board boards/empty-2x3.txt --time 0.5 --warm-up
```
The included `bin/solve_sudoku` binary (used by the framework to detect taboo moves) is built for macOS. The full framework documentation is in [`README.txt`](README.txt).

### Outcome
A working competitive sudoku agent that beats the course baselines by combining a well-pruned, anytime search with an evaluation that values both points and position, chosen after building and comparing five different approaches.

### Team
Team 32, three members: [Sibi Karthik C V](https://github.com/sibi15), [sujitha3924](https://github.com/sujitha3924) and Shruti. The game framework, baseline players and solver are provided by the course and released under the GPL-3.0 licence.

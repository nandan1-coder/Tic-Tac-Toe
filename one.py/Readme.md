# ❌⭕ Tic Tac Toe Game

A two-player, console-based Tic Tac Toe game written in Python 3. Players X and O take turns choosing a position from 1 to 9 on a 3 × 3 board.

## 📖 About the Project

The first player to get three marks in a row, column or diagonal wins. If all nine cells fill up without a winner, the game is a draw. The project practises functions, lists, loops, conditions and exception handling.

## 📋 Project Details

 Field  Details 

- #Project Title 
- #Tic Tac Toe Game 
- #Student Name : Nandan Kumar Ray 
- #ERP ID : RU-26-02777 
- #Email : nandan.kumar@rungta.org 
- #Section :B2 

## 🎯 Features

- 3 × 3 board with positions numbered 1 to 9
- Two players, with X moving first
- Rejects text and numbers outside 1–9
- Blocks positions that are already taken
- Detects wins and shows the winning line
- Detects a draw
- Option to play again

## 🧠 Concepts Used

- Functions: `display_board()`, `check_winner()`, `play_game()`
- Lists (board and winning lines)
- `while` and `for` loops, conditions
- `try` / `except` for input validation
- String handling and game logic

## ⚙️ Requirements

Python 3.x (no external libraries needed). Check your version with `python --version`.

## ▶️ How to Run

Save the program as `tic_tac_toe.py`, open a terminal in the same folder and run:

```bash
python tic_tac_toe.py
```

## 🎮 Controls

Type a position number and press Enter. After a game, type `y` to play again; anything else exits.

```
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

## 🧪 Test Cases

Moves are listed in turn order, starting with X.

| No. | Test | Input | Expected Output |
|---|---|---|---|
| 1 | Player X wins | 1, 4, 2, 5, 3 | Player X wins! Winning line: 1 2 3 |
| 2 | Player O wins | 1, 4, 2, 5, 9, 6 | Player O wins! Winning line: 4 5 6 |
| 3 | Position above 9 | 10 | Invalid position. Enter a number from 1 to 9. |
| 4 | Position below 1 | 0 | Invalid position. Enter a number from 1 to 9. |
| 5 | Non-numeric input | abc | Invalid position. Enter a number from 1 to 9. |
| 6 | Position already taken | X = 1, O = 1 | Position already taken. Choose another position. |
| 7 | Draw | 1, 2, 3, 5, 4, 6, 8, 7, 9 | Board is full after 9 moves. It's a draw! No moves left. |
| 8 | Play again | y after a game | A new game starts with an empty board |
| 9 | Exit game | n after a game | Thank you for playing! |

## 🔍 How It Works

1. The board is stored as a list of nine strings.
2. Each input is checked to be a number from 1 to 9 and a free cell.
3. The mark is placed and `check_winner()` tests the 8 winning lines.
4. If there is no winner, the turn passes to the other player.
5. After 9 moves without a winner, the game is a draw.

## 📁 Project Structure

```
tic-tac-toe/
├── tic_tac_toe.py
└── README.md
```

## 🚀 Possible Improvements

- Computer opponent
- Player names and a scoreboard
- Graphical version using Tkinter or Pygame

## ✅ Conclusion

This project demonstrates basic Python programming concepts through a complete two-player game with winner detection, draw detection, input validation and replay.

## 👨‍🏫 Project Mentor

Mentored by: Mr. Satyaprakash Sethy  
GitHub: @SARYAPRAKASHSETHY  
Role: Python Mentor / Technical Guide

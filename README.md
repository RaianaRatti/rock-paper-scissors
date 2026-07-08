# Rock Paper Scissors

A browser-based Rock Paper Scissors game built with vanilla JavaScript, HTML, and CSS. Play against the computer, track your score across sessions, and use keyboard shortcuts for faster play.

## Demo

Watch a demo here!

![Demo Video](https://github.com/user-attachments/assets/295f142b-67b3-4354-8f5c-7ac0ff966ed3)

## Features

- Play Rock, Paper, or Scissors against a computer opponent with random moves
- Score tracking (wins, losses, ties) saved with `localStorage`, so your score persists across page reloads
- Reset button to clear the score
- Keyboard shortcuts: press `r` for rock, `p` for paper, or `s` for scissors
- Auto Play mode that lets the game play itself automatically

## How to Play

1. Click the Rock, Paper, or Scissors button (or press `r`, `p`, or `s` on your keyboard)
2. The computer makes its move automatically
3. The result (win, lose, or tie) is displayed along with both moves
4. Your score updates and is saved automatically
5. Click Reset to clear your score at any time

## Technologies Used

- HTML
- CSS
- JavaScript (vanilla, no frameworks)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/RaianaRatti/rock-paper-scissors.git
cd rock-paper-scissors
```

Then open `index.html` in your browser. No build steps or dependencies are required.

## Project Structure

```
rock-paper-scissors/
├── index.html
├── style.css
├── script.js
└── images/
    ├── rock-emoji.png
    ├── paper-emoji.png
    └── scissors-emoji.png
```

Note: adjust this structure to match your actual file and folder names if they differ.

## Notes

Score data is stored in the browser's `localStorage`, so it is specific to the browser and device you are using. Clearing your browser data will also clear your saved score.

## Author

Raiana Ratti
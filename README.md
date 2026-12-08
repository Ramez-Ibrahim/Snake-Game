# Snake Game

This is a simple implementation of the classic Snake game using Python's Tkinter library, based on a tutorial from a YouTube video.

## How to Play

- Use the arrow keys to control the direction of the snake:
  - Up: Move up
  - Down: Move down
  - Left: Move left
  - Right: Move right
- The goal is to eat the red food to grow the snake and increase your score.
- The game is over if the snake runs into the walls or itself.

## Installation

1. Make sure you have Python installed on your system. You can download it from [python.org](https://www.python.org/).
2. Run `python -m tkinter` to check that Tk opens a demo window. If it is unavailable, install a Python distribution that includes Tk (such as the python.org installer on Windows or macOS), or install the matching Tkinter package from your Linux distribution (for example, `python3-tk` on Debian or Ubuntu).
3. Clone this repository and enter the `Snake-Game` directory.

## Running the Game

Navigate to the directory where the game script is located and run the following command:
```bash
python snake.py
```

## Code Overview

- `Tile` class: Represents a single tile in the game, used for both the snake and the food.
- The game window is created using Tkinter and centered on the screen.
- The `change_direction` function handles the direction change based on the user's key presses.
- The `move` function updates the position of the snake and checks for collisions.
- The `draw` function draws the snake and the food on the canvas and handles the game over scenario.

## Future Improvements

- Add levels with increasing difficulty.
- Add a high score feature.
- Implement different types of food with different effects.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

- This game is inspired by the classic Snake game.

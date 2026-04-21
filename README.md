# Pacman Game

A simple Pacman-inspired game built with Python and Pygame.

## Description

This is a basic implementation of a Pacman-like game where you control Pacman (yellow circle) to collect food while avoiding the enemy (red circle). The enemy automatically chases the food, creating a dynamic gameplay experience.

## Features

- **Player Control**: Move Pacman using arrow keys
- **AI Enemy**: Enemy automatically pursues the food
- **Collision Detection**: Handles collisions between Pacman, enemy, and food
- **Scoring System**: Points awarded when collecting food
- **Wrap-around Movement**: Characters can move off one edge and appear on the opposite side
- **Real-time Display**: Live score tracking and object information display

## Requirements

- Python 3.x
- Pygame library

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/pacman_game.git
   cd pacman_game
   ```

2. Install Pygame:
   ```bash
   pip install pygame
   ```

## How to Run

Run the main game file:
```bash
python main.py
```

## Controls

- **↑** Arrow Key: Move Pacman up
- **↓** Arrow Key: Move Pacman down
- **←** Arrow Key: Move Pacman left
- **→** Arrow Key: Move Pacman right

## Game Mechanics

- **Pacman** (yellow circle): Player-controlled character
- **Enemy** (red circle): AI-controlled opponent that chases food
- **Food** (white rectangle): Collectible item that appears randomly

### Scoring
- Pacman earns 1 point when collecting food
- Enemy earns 1 point when collecting food first

### Collisions
- When Pacman collides with food: Food relocates, Pacman scores +1
- When Enemy collides with food: Food relocates, Enemy scores +1
- When Pacman collides with Enemy: Both characters relocate to random positions

## Game Structure

The game consists of four main Python files:

- `main.py`: Main game loop and event handling
- `pacman.py`: Pacman class with movement and drawing methods
- `enemy.py`: Enemy class with AI movement towards food
- `food.py`: Food class for collectible items

## Version

Version 1.0 - Basic implementation with core gameplay mechanics.

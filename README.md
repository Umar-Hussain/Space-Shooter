# Space Shooter

A 2D arcade space shooter written in C++ with SFML. Fly your fighter, blast falling asteroids, and take down the enemy mothership before your hull gives out.

## Gameplay

- Asteroids fall from the top of the screen. Shoot them for **50 points**; colliding with one costs **50 health**.
- At **50 points** the enemy mothership arrives and starts firing. Each hit on it scores **100 points**; each of its shots costs you **30 health**.
- At **100 points** smaller enemy fighters start spawning.
- You start with **200 health**. Destroy the mothership to end the run, or lose all your health and it's game over.

## Controls

| Key | Action |
|---|---|
| `S` (on menu) | Start game |
| `W` `A` `S` `D` | Move |
| `Space` | Shoot |
| `R` (on game-over screen) | Play again |

## Features

- Animated asteroid explosions (25-frame smoke sequence)
- Enemy AI that moves and shoots on a timer
- Bullet pool with axis-aligned collision detection
- Score and health HUD
- Menu, game and game-over screens

## Tech stack

C++17 · SFML 2.5+ (graphics, window, system) · CMake

## Project structure

```
main.cpp        Game loop, spawning, collisions, screen states
Player.h        Player ship, movement, shooting, health
Bullet.h        Player bullets
Enemy.h         Mothership and small enemy fighters
Asteroids.h     Falling asteroids and explosion animation
FighterJet.h    Fighter wrapper used by the game loop
GameScreen.h    Background
Menu.h          Start screen
gameOver.h      Game-over screen
assets.zip      Textures, backgrounds and font
```

## Build and run

Install SFML first:

```bash
# Ubuntu / Debian
sudo apt install libsfml-dev
# macOS
brew install sfml
```

Then build with CMake (this also unpacks `assets.zip` into the build folder):

```bash
cmake -S . -B build
cmake --build build
cd build && ./space_shooter
```

**Windows / Visual Studio**: create a project with `main.cpp` and the headers, link SFML, unzip `assets.zip` next to the executable and run.

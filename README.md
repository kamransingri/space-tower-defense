# Space Tower Defense

A real-time, lane-based tower defense game in Java and JavaFX. Place robot defenders on a grid to hold off waves of alien invaders, collect energy to pay for them, and spend the coins you win on new defenders.

<p>
  <img src="src/main/resources/pictures/defenders/RobotShooter.png" alt="Robot Shooter" height="72">
  <img src="src/main/resources/pictures/defenders/RobotShield.png" alt="Robot Shield" height="72">
  <img src="src/main/resources/pictures/defenders/RobotMineActivated.png" alt="Robot Mine" height="72">
  &nbsp;&nbsp;
  <img src="src/main/resources/pictures/enemies/BasicAlien.png" alt="Basic Alien" height="72">
  <img src="src/main/resources/pictures/enemies/DashingAlien.png" alt="Dashing Alien" height="72">
  <img src="src/main/resources/pictures/enemies/StealerAlien.png" alt="Stealer Alien" height="72">
</p>

Write-up: [kamransingri.github.io/projects/space-tower-defense.html](https://kamransingri.github.io/projects/space-tower-defense.html)

## How to play

1. Press **Start Game**. You begin with 100 energy.
2. Click energy as it falls from the top of the screen to collect it.
3. Pick a defender from the buttons on the right, then click a square on the 8 × 10 grid to place it.
4. Aliens enter from the right. If one reaches the left edge, you lose. Clear the last wave to win coins.
5. Between games, spend coins in the **Shop** tab to unlock more defenders.

## What's in the game

**Defenders**

| Defender | Energy cost | Shop price | What it does |
| --- | --- | --- | --- |
| Robot Shooter | 60 | starting unit | Fires lasers at aliens in its own row |
| Robot Shield | 80 | 200 coins | Blocks the lane with twice the Shooter's health |
| Robot Mine | 120 | 250 coins | Arms after a few seconds, then wipes out nearby aliens in its row when one touches it |

**Aliens**

| Alien | Behavior |
| --- | --- |
| Basic Alien | Walks down its row and attacks the first defender it reaches |
| Dashing Alien | Alternates bursts of speed with normal walking |
| Stealer Alien | Stops to grab falling energy and heals if it gets it; click the stolen energy to take it back |

**Systems**

- A large wave every 30 seconds, with single aliens in between. Each game has 3 or 4 waves.
- Defeated aliens sometimes drop energy or a power-up: one slows every alien, the other speeds up defenders' lasers. Uncollected power-ups disappear after 5 seconds.
- Winning pays out coins that carry over to the shop.

## Run it

Requires a JDK (22 or newer). Maven downloads JavaFX for you.

```bash
mvnw.cmd clean javafx:run      # Windows, using the included Maven wrapper
mvn clean javafx:run           # macOS / Linux, with Maven installed
```

## How the code is organized

All classes are in `src/main/java/com/example/template/`.

| Area | Classes |
| --- | --- |
| Game loop and UI | `HelloController` (JavaFX `AnimationTimer` loop, input, drawing, shop), `HelloApplication`, `hello-view.fxml` |
| Defenders | `Defender` → `RobotShooter`, `RobotShield`, `RobotMine` |
| Aliens | `Enemy` → `BasicAlien`, `DashingAlien`, `StealerAlien` |
| Waves and spawning | `WaveManager` (wave timer, alien mix, energy and power-up drops) |
| Board and items | `GridSpot`, `Projectile`, `Energy`, `PowerUp`, `PlayerInfo` (energy, coins, owned defenders) |

Each alien and defender type is its own subclass, so new types can be added without changing the core loop. Defenders only target aliens in their own row, and every timed behavior (attacks, dashes, spawns, mine arming) runs off `System.nanoTime()` timers inside the one game loop.

Sprites are in `src/main/resources/pictures/`.

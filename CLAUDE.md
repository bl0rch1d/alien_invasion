# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

```bash
python alien_invasion.py
```

Must be run from the repository root — `Ship`, `Alien`, and `PowerUp` load images via the relative path `./images/...`, so launching from any other CWD will crash on asset load.

The only runtime dependency is `pygame`. There is no `requirements.txt`, `pyproject.toml`, lockfile, test suite, linter config, or CI in this repo — do not invent commands for them.

Controls: `←/→` move, `Space` fire, `P` start (after losing), `Q` quit, mouse click on the Play button to start.

## Architecture

The game is a classic pygame loop with a deliberately procedural (not OOP) update layer.

**Entry point — `alien_invasion.py`:** constructs `Settings`, `GameStats`, `Scoreboard`, `Ship`, the `Button`, and three `pygame.sprite.Group`s (`bullets`, `aliens`, `powerups`), then runs an infinite `while True` loop that calls into `core.game_functions` (imported as `gf`) for every tick. The main loop itself contains no game logic — it just dispatches to `gf.check_events`, `gf.update_bullets`, `gf.check_powerup_collisions`, `gf.update_aliens`, and `gf.screen_update`.

**`core/game_functions.py`** is the heart of the game. It is a flat module of free functions that all take the same long argument list (`ai_settings, screen, stats, sb, ship, aliens, bullets, ...`) and mutate that shared state in place. When adding behavior, follow this pattern rather than introducing new classes — most "state" lives as attributes on `ai_settings` or `stats`.

**State ownership:**
- `core/settings.py` — `Settings` holds both *static* config (screen size, colors, fleet drop speed) and *dynamic* config (speed factors, fleet direction, alien point value) that resets each game via `initialize_dynamic_settings()` and ramps up after each cleared fleet via `increase_speed()`. Powerup state (`mega_bullet_active`, `super_sonic_bullets_active`, `alien_freezing_active`, `additional_ship_active`, `current_time`) also lives here as flags toggled by `game_functions`.
- `core/game_stats.py` — `GameStats` tracks `ships_left`, `score`, `level`, `high_score`, and the `game_active` flag. `high_score` is **not persisted** between runs; it resets to 0 on each launch.
- `core/scoreboard.py` — `Scoreboard` re-renders text images via `prep_*` methods. After mutating any displayed stat (score, level, ships_left), call the matching `sb.prep_*()` to refresh the rendered image.

**`entities/`** — sprite classes (`Ship`, `Alien`, `Bullet`, `PowerUp`) extending `pygame.sprite.Sprite`, plus `Button` (not a sprite). Each sprite stores a float position (`self.x` or `self.y`) alongside its integer `rect` so sub-pixel speed factors accumulate correctly — when adding movement, update the float first then assign to `rect`.

**Fleet generation** (`create_fleet` → `get_number_aliens_x` / `get_number_rows` → `create_alien`) computes how many aliens fit on screen given the alien sprite's own width/height. `check_fleet_edges` + `change_fleet_direction` drive the classic horizontal sweep + drop pattern using `ai_settings.fleet_direction` (`±1`).

**Powerup system** (`create_powerup`, `get_powerup_type`, `activate_powerup`, `check_powerup_collisions`): when a bullet kills an alien, `create_powerup` rolls against `ai_settings.powerup_probability_range` (which decreases each level, making powerups more frequent). On ship pickup, `get_powerup_type` randomly picks one of four flags on `ai_settings`; `activate_powerup` is called every frame and self-expires each effect by comparing `int(time.time())` against `ai_settings.current_time + duration`. Adding a new powerup means: a flag on `Settings`, a branch in `get_powerup_type`, and a timed block in `activate_powerup`.

**Collision flow:** `update_bullets` → `check_bullet_alien_collisions` uses `pygame.sprite.groupcollide(bullets, aliens, True, True)` (both destroyed on hit), awards `ai_settings.alien_points` per kill, then if `len(aliens) == 0` empties bullets, calls `increase_speed()`, increments level, and rebuilds the fleet. `update_aliens` → `ship_hit` / `check_aliens_bottom` handles loss-of-life.

## Conventions

- All `game_functions` helpers receive shared state as positional args in a consistent order: `(ai_settings, screen, stats, sb, ...)`. Preserve this ordering when adding new functions or call sites — there are no kwargs in use.
- Screen redraws are centralized in `gf.screen_update`; per-frame draw order matters (bullets behind ship/aliens, scoreboard on top, play button only when `not stats.game_active`).
- The repo uses Python's `pygame.sprite.Group` extensively — prefer adding to existing groups over tracking sprites in plain lists.

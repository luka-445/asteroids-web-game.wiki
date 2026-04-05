# Project Summary

Over the course of the term, I developed a WebGL-based Asteroids-style game with a Node.js backend for leaderboard functionality. The project focused on combining graphics programming concepts with full-stack web development, including rendering, input handling, game logic, and server communication.

The final result is a playable browser-based game featuring real-time gameplay, collision detection, scoring, and persistent leaderboard storage.

## Progress Over the Term
### Early Stage
* Set up project structure (frontend + backend separation)
* Created WebGL rendering pipeline
* Implemented basic player ship (triangle rendering)
* Established input system for movement
### Mid Development
* Added asteroid spawning system
* Implemented projectile shooting mechanics
* Developed collision detection:
* Player vs asteroid
* Projectile vs asteroid
* Introduced scoring system and timer
* Began UI overlay (score + time display)
### Late Development
* Implemented asteroid splitting mechanics
* Built game over system and transition screen
* Developed leaderboard backend using Node.js
* Integrated frontend with backend using fetch API
* Fixed UI issues (button alignment, font rendering)
* Debugged gameplay issues (collision edge cases, speed balancing)

## Major Decisions
1. Using WebGL Instead of a Game Engine

I chose WebGL to gain a deeper understanding of low-level rendering concepts rather than relying on a game engine. This decision made development more challenging but significantly improved my understanding of graphics pipelines, buffers, and shaders.

2. Separating Frontend and Backend

The project was structured with:

Frontend: WebGL + JavaScript
Backend: Node.js + Express

This separation allowed for modular development and made it easier to manage features like the leaderboard.

3. Continuous Asteroid Spawning

Instead of wave-based spawning, I implemented continuous asteroid spawning to create a more dynamic and unpredictable gameplay experience.

4. Manual Collision Handling

All collision detection was implemented manually rather than using a physics engine. This provided more control but required careful debugging.

5. Local Database for Leaderboard

A simple local database solution was used for storing leaderboard data. This decision simplified implementation but limits cross-user data sharing.

## Contributions
This was an individual project so all contributions were done by me.
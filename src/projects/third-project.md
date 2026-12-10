---
title: Chaos Coin
emoji: " "
date: 2026-12-10T21:07:05.288Z
summary: Tactical roguelike coin-builder
metaDescription: ""
tags:
  - Unity
  - Blender
  - FLStudio
  - Steam
  - FMOD
---
***A roguelike coinbuilder releasing on Steam in January 2027***

![Capsule art from Chaos Coin, a roguelike coin-builder game](/src/assets/img/chaoscoincapsule.jpg)

Chaos Coin is a roguelike coin-builder with 1D tactical combat. Players use two characters per run to build a pool of unique coins with different actions on each face, fighting in lane-based tactical combat. Full development on this solo project began in November 2024, and Chaos Coin is releasing on Steam in January 2027 with Steam Deck support.

* My use of the Services pattern from Monster Jaunt has expanded. Many more game operations like autosaving and asset loading use Services to control access and facilitate testing.
* I﻿ iterated on the "BattleBoard" system created for Infinikin to support more involved UI and game flow tasks. Requests for visual and audio effects can be trivially made alongside coin effect logic, and they are only processed if their relevant Services are active.
* I﻿'ve made continued use of NUnit and Unity's built-in test framework to maintain code coverage, adding tests alongside bug fixes and feature development. (Not fully test-driven, but in that direction!)
* A﻿ccessibility features were prioritized from the onset. Configurable text size and input styles were introduced early and maintained throughout development.
* I﻿'ve worked with a publisher for improved marketing and player outreach. I also collaborated with other developers for audio mixing and text editing.

S﻿ee more: <https://store.steampowered.com/app/3596130/Chaos_Coin>
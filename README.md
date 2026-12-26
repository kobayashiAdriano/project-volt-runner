# Project Volt Runner

**A fast-paced 2D action platformer built in Unity 6, produced with an AI-assisted pipeline for art, gameplay iteration and automated QA.**

> **Please read this manifesto through to the end.** It explains what the game is, why it is being made, how it is being built, and where it is heading. The source code and game assets are private. This page describes the game and the production approach at a high level.

## What it is

Project Volt Runner is a 2D action platformer focused on speed, movement and close combat. The hero is a monkey with an electric twist: during a dash, it turns into a ball of lightning and fries the pig enemies in its path. The adventure builds toward a boss fight against the pig king.

The game runs on Unity 6 and is one of my most advanced projects. It has playable builds, a development report, and automated tests.

## Why it is being built

Classic side-scrolling platformers are built on tight controls, readable action and memorable characters. Volt Runner aims for that feel with a hero whose signature move, the lightning dash, doubles as both movement and attack, which keeps combat fast and aggressive.

For new worlds and stages, the design reference is the structure and feel of classic platformers in the tradition of Donkey Kong Country, without copying them.

## Features

- Fast movement and combat built around the lightning dash.
- Combo attacks, including a multi-hit combo finisher.
- Ranged attacks with fireballs.
- Pig enemies and a final boss encounter.
- An energy system that regenerates on its own and quickly, keeping the pace high.
- Menus, save system and character voices.
- Automated tests that run against the project.

Combat and feel have gone through several rounds of polish based on playtesting, including fixes to hit detection on the dash and combos, and animation coverage for every attack.

## How it is being built

I am a solo developer directing AI-assisted production. At different stages, the work was organized as a small multi-agent pipeline:

- **Gameplay and integration**, where one agent was responsible for writing changes into the Unity project.
- **Art and animation**, where character animations are produced from an approved reference, turned into side-view animation frames, cleaned up, aligned and assembled into sprite sheets for Unity.
- **Automated QA**, where tests check the build after changes.

Later, production continued with a single coordinating assistant driving local command-line AI tools on my PC. In both setups, Grok coordinates the workflow, and I review builds by playing them and deciding what gets fixed next.

## Current direction

The project is advanced and stable, with the hero, the boss, interface, save system and voices integrated and tests passing. Development moves in focused sessions. The remaining work is continued polish and building out new worlds and stages.

---

If you are reviewing this for the **Grok for Builders** selection or would like deeper technical details, private repository walkthroughs, or live demos, please reach out via the email on my application (or DM `@KMassaharo` on X).

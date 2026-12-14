<h1 align="center">Desktop Pet</h1>

<p align="center">
  <img src="media/fluffy-idle.png" width="150" alt="Fluffy">
  <img src="media/uxie-idle.png" width="150" alt="Uxie">
  <img src="media/critter-idle.png" width="150" alt="Critter">
</p>

<p align="center">A little buddy that lives on my Windows desktop.</p>

It walks along the taskbar, sits on top of my windows, reacts to what I do and keeps me focused. I wanted something cute that also helps, and that costs nothing: plain 2D art drawn by the CPU, **no AI model and zero GPU memory**, so it never slows my games down.

> **This is a showcase repo.** The source code is private.

## Four pets, swap anytime

Baby Manoj (a chibi me, with 7 outfits), Fluffy (a fur ball in a robot shell), a 2D [Uxie](https://github.com/Manoj-lab777/uxie) and Critter. Swapping pets makes a little *poof* cloud.

## What it does

| Do this | It does this |
|---|---|
| Click it | Gets happy, each pet has its own move |
| Drag and throw it | Falls with gravity and lands on the taskbar or on a window |
| Move a window it sits on | Rides along |
| Play music | Dances with music notes |
| Launch a game | Cheers, then hides while the game is fullscreen |
| CPU goes above 90% | Sweats |
| Walk away for 5 min | Falls asleep |

**Focus mode** is a pomodoro timer where the pet works on a tiny laptop and gets upset if I open YouTube or Discord. **Reminders** for water, eye breaks and sleep wait for my break. **Auto outfits** change with what I'm doing: astronaut in focus mode, gamer hoodie during games, dino onesie at night, kurta and veshti on festival days.

<p align="center">
  <img src="media/fluffy-happy.png" width="130" alt="Fluffy happy">
  <img src="media/uxie-happy.png" width="130" alt="Uxie happy">
  <img src="media/critter-happy.png" width="130" alt="Critter happy">
</p>

## Built with

Python 3.12 and PySide6 (a transparent window with physics), psutil and pycaw to read the PC, and a local port so Uxie can control it by voice.

## Status

Built in October 2026. Finished and running.

## Copyright

Copyright (c) 2026 Manoj ([@Manoj-lab777](https://github.com/Manoj-lab777)). All rights reserved, including the pet characters and art. See [COPYRIGHT.md](COPYRIGHT.md).

# Hey, I'm Leon Miller

I go by Korrizits online. I like figuring out how things work by trying to build my own version. That's how I ended up with a singing app, a game editor and a desk phone plugged into my laptop.

[YouTube](https://www.youtube.com/@Korrizits) · [LinkedIn](https://www.linkedin.com/in/leon-miller-anderson/)

---

## Lately I've been working on a desk phone

It's a Poly VVX 250. When I pick it up and dial **101**, I'm calling [Deskline AI](https://github.com/Korrizits/Deskline-AI) on my Windows laptop. I can ask it a question, have it open an app or tell it to call me back in five minutes.

The phone and laptop talk over Ethernet. I don't need a phone plan, and the whole conversation can happen offline.

I've got audio working both ways on the actual handset. Background noise still trips up the speech recognition.

[How I set it up](https://github.com/Korrizits/Deskline-AI#readme) · [How the calls work](https://github.com/Korrizits/Deskline-AI/blob/main/sip.py)

---

## Two apps I'm working on

### [Ditty Revival](https://github.com/Korrizits/ditty-revival)

Remember Ditty? You'd type a message and it would sing it back to you. I rebuilt it for Windows, Mac and iPhone. You can pick from 19 voices, add a GIF and save the video.

One bug I liked tracking down: the singer would stress **PIZZA** but ignore **CORAZÓN**. Turns out I'd only taught it to recognize capital letters from A to Z.

[Watch a Ditty](https://github.com/Korrizits/ditty-revival/blob/v0.4.0/web/featured.mp4) · [How I fixed the accent bug](./notes/ditty.md) · [Downloads](https://github.com/Korrizits/ditty-revival/releases/latest)

### [Open Bot](https://github.com/Korrizits/Open-Bot)

I wanted to ask one assistant to write a draft and another to pick it apart without copying messages between apps. Open Bot lets me bring both into the same chat. It runs on Windows, Mac and iPhone.

A lot of my testing comes down to little things like [what should happen when I type “continue”?](./notes/open-bot.md)

[Download Open Bot](https://github.com/Korrizits/Open-Bot/releases/latest)

---

## Game projects

**[Grow an Island · Beacon Bay](https://www.roblox.com/games/80804407262379/Grow-an-Island-Beacon-Bay)** is my Roblox game. You start with a mango tree and eventually get to build a Ferris wheel. There are eight islands to explore. Playtesting is friends-only for now.

**[RBLX-CLONE](https://github.com/Korrizits/RBLX-CLONE)** is my attempt at building a game platform in C++. Press Play in the [editor](https://github.com/Korrizits/RBLX-CLONE/blob/main/src/Editor.cpp) and it starts a local server. I wrote about [why it waits 30 seconds to shut down](./notes/game-server.md) after the last player leaves.

---

I'm hoping to study computer science or AI at Purdue University in West Lafayette.

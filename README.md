<p>
<picture>
  <source media="(max-width: 700px)" srcset="./assets/banner-small.svg">
  <img src="./banner.svg" width="100%" alt="Leon Miller · Local AI, audio and games">
</picture>
</p>

I build software that runs on the devices I have around me. Right now, I’m teaching a desk phone to answer questions offline.

<a href="https://www.linkedin.com/in/leon-miller-anderson/"><img src="./assets/linkedin.svg" height="17" alt="" align="absmiddle"> LinkedIn</a> &nbsp; &nbsp; <a href="https://www.youtube.com/@Korrizits"><img src="./assets/youtube.svg" height="18" alt="" align="absmiddle"> YouTube</a> &nbsp; &nbsp; [GitHub activity](https://github.com/Korrizits?tab=overview#js-contribution-activity-description)

## What I’m building

### <img src="./assets/phone.svg" width="24" alt=""> &nbsp;[Deskline AI](https://github.com/Korrizits/Deskline-AI)

**In development · Poly VVX 250 + Windows**

I want to pick up the handset, dial an AI assistant and hear it answer even when the internet is down. I’m also working on the other half of the conversation — getting the phone to ring when the assistant calls me.

The phone connects to a laptop over Ethernet. The laptop turns speech into text, runs a small language model and speaks the reply.

[Explore the voice code](https://github.com/Korrizits/Deskline-AI/blob/main/voice.py) · [Phone setup code](https://github.com/Korrizits/Deskline-AI/blob/main/provision.py)

---

### <img src="./assets/chat.svg" width="24" alt=""> &nbsp;[Open Bot](https://github.com/Korrizits/Open-Bot)

**Windows · Mac · iPhone**

I built Open Bot so I could ask one assistant to draft an answer and another to review it in the same chat. Each device keeps its own workspace, and my iPhone can run a model offline.

[Download Open Bot](https://github.com/Korrizits/Open-Bot/releases/latest) · [How I test prompts](./notes/open-bot.md)

---

### <img src="./assets/voice.svg" width="24" alt=""> &nbsp;[Ditty Revival](https://github.com/Korrizits/ditty-revival)

**Windows · Mac · iPhone**

Type a message, pick one of 19 voices and turn it into a sung lyric video. I rebuilt Ditty so the singing and video export work offline, even on a phone.

[Watch a sample](https://github.com/Korrizits/ditty-revival/blob/v0.4.0/web/featured.mp4) · [Download Ditty](https://github.com/Korrizits/ditty-revival/releases/latest) · [iPhone setup](https://github.com/Korrizits/ditty-revival/tree/main/ios)

## Games and experiments

### <img src="./assets/island.svg" width="24" alt=""> &nbsp;[Grow an Island · Beacon Bay](https://www.roblox.com/games/80804407262379/Grow-an-Island-Beacon-Bay)

My Roblox game starts with one mango tree. Explore eight islands, fish at Pearl Shoals and team up for Fruit Fall. The playtest is currently friends-only.

---

### <img src="./assets/world.svg" width="24" alt=""> &nbsp;[RBLX-CLONE](https://github.com/Korrizits/RBLX-CLONE)

I’m building a C++ game platform to learn how an editor, client and server fit together. Press Play in the editor and a local server starts. Leave the world empty for 30 seconds and it shuts down.

[World editor](https://github.com/Korrizits/RBLX-CLONE/blob/main/src/Editor.cpp) · [Why the server waits 30 seconds](./notes/game-server.md)

---

<details>
<summary><strong>More about me and my build notes</strong></summary>

I’m an aspiring AI engineer. I hope to study computer science or AI at Purdue University in West Lafayette, with a focus on software engineering.

- [Keeping lyrics in sync with a singing voice](./notes/ditty.md)
- [Testing how different assistants follow instructions](./notes/open-bot.md)
- [Managing the lifetime of a game server](./notes/game-server.md)

</details>

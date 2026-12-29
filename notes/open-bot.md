[Leon Miller](https://github.com/Korrizits) / [Open Bot](https://github.com/Korrizits/Open-Bot)

# What does “continue” mean?

In one of my Open Bot tests, an assistant is partway through checking a release. The automated tests passed, but the installer still needs verification. I type `continue`. The installer should be next.

What if I type `Continue the paragraph with a different tone.` instead? Now I want help writing. The installer can wait.

## When to add a prompt

In a direct chat, the [message check](https://github.com/Korrizits/Open-Bot/blob/7b8de0f19a259ffb3b5d20e7cb4e33654b037955/src/bridge.cjs#L753-L770) looks at the whole request. Here’s what happens with five variations.

| What I type | Resume prompt |
| --- | --- |
| `continue` | Added |
| `cotinue` | Added |
| `Continue the paragraph.` | Skipped |
| `resume please` | Added |
| `Please resume.` | Skipped |

The last two rows show a limitation. The rule accepts “please” after the command. Put it first and the assistant gets the request without the extra instruction.

When the rule matches, the [bridge](https://github.com/Korrizits/Open-Bot/blob/7b8de0f19a259ffb3b5d20e7cb4e33654b037955/src/bridge.cjs#L1432-L1437) adds a [system prompt](https://github.com/Korrizits/Open-Bot/blob/7b8de0f19a259ffb3b5d20e7cb4e33654b037955/src/bridge.cjs#L297-L303) asking the assistant to find unfinished work, preserve earlier constraints and skip completed steps.

## What the tests tell me

The [first test](https://github.com/Korrizits/Open-Bot/blob/7b8de0f19a259ffb3b5d20e7cb4e33654b037955/tests/coworker-behavior.test.cjs#L337-L361) checks which messages match. The [second](https://github.com/Korrizits/Open-Bot/blob/7b8de0f19a259ffb3b5d20e7cb4e33654b037955/tests/coworker-behavior.test.cjs#L384-L439) uses the release example and captures the request before it reaches a model.

These tests tell me what Open Bot sends. To find out whether the prompt works, I’d compare the first action each model takes. Does it check the installer or rerun the tests?

<details>
<summary>Run both tests locally</summary>

From the Open Bot repository with Node.js 22 or newer and dependencies installed, run the following command.

```sh
node --test --test-name-pattern=continuation \
  tests/coworker-behavior.test.cjs
```

The second test uses a simulated provider. Neither test needs an API key.

</details>

[Architecture](https://github.com/Korrizits/Open-Bot/blob/main/docs/ARCHITECTURE.md) · [Windows setup](https://github.com/Korrizits/Open-Bot/blob/main/docs/INSTALLATION.md)

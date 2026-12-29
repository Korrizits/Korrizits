[Leon Miller](https://github.com/Korrizits) / [Ditty Revival](https://github.com/Korrizits/ditty-revival)

# What all caps sound like

I rebuilt Ditty to turn typed messages into sung videos. The browser version uses a local Node.js server. The [iPhone app](https://github.com/Korrizits/ditty-revival/tree/main/ios) renders on the phone with ONNX Runtime and AVFoundation.

<p align="center">
  <img width="27%" src="https://raw.githubusercontent.com/Korrizits/ditty-revival/fd01873966ea55210f310de5b95744a695515153/docs/screens/home.png" alt="Ditty home screen with the featured cat video">
  <img width="27%" src="https://raw.githubusercontent.com/Korrizits/ditty-revival/fd01873966ea55210f310de5b95744a695515153/docs/screens/songs.png" alt="Song picker with previews">
  <img width="27%" src="https://raw.githubusercontent.com/Korrizits/ditty-revival/fd01873966ea55210f310de5b95744a695515153/docs/screens/enhance.png" alt="Video preview with the words My cat just stole my pizza">
</p>

## One word in capitals

Type “My cat just stole my **PIZZA**!” and the singer leans into the last word. The word pulses on screen as you hear it. Capitalize the whole sentence and the effect goes away. There’s no single word to stress.

The tricky case was Spanish. The singer used a pattern that recognized only A through Z as capitals. The Ó in **CORAZÓN** was enough to break the match.

## Sharing the rule

I moved the [capitalization check](https://github.com/Korrizits/ditty-revival/blob/fd01873966ea55210f310de5b95744a695515153/backend/src/text.js#L79-L82) into a shared module. It now uses Unicode letter categories. A word needs at least two uppercase letters and no lowercase letters, so the English pronoun “I” won’t trigger it.

The [timing code](https://github.com/Korrizits/ditty-revival/blob/fd01873966ea55210f310de5b95744a695515153/backend/src/alignment.js#L5-L13), [singer](https://github.com/Korrizits/ditty-revival/blob/fd01873966ea55210f310de5b95744a695515153/backend/src/synth/phrasing.js#L13-L31) and [video](https://github.com/Korrizits/ditty-revival/blob/fd01873966ea55210f310de5b95744a695515153/backend/src/video/scene.js#L42-L59) all use that rule. Each also checks for lowercase text elsewhere in the message.

The [regression test](https://github.com/Korrizits/ditty-revival/blob/fd01873966ea55210f310de5b95744a695515153/backend/test/spanish.test.js#L33-L49) checks both Spanish voices. It compares the emphasized vowels with the highlighted word on screen, then checks that an all-caps sentence keeps the same timing as its lowercase version.

[See the fix](https://github.com/Korrizits/ditty-revival/commit/cf1f00b85115b301b8ab6091d1694c790d176a9d) · [Run Ditty locally](https://github.com/Korrizits/ditty-revival#get-the-app)

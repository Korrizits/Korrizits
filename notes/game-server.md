[Leon Miller](https://github.com/Korrizits) / [RBLX-CLONE](https://github.com/Korrizits/RBLX-CLONE)

# When the last player leaves

My Windows game platform prototype starts a local C++ server when someone presses Play. The web app can reuse that server for the next player. When the last player leaves, I give them 30 seconds to come back before shutting it down.

## Why the countdown needs a start time

The [C++ server](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/src/Server.cpp#L207-L230) reports the player count whenever it changes and at least once every [five seconds](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/src/Server.cpp#L56-L57). If each report of zero players started a fresh 30-second timer, the next update would always beat the timer.

I store the time the server **first became empty**. If another update arrives ten seconds later, there are 20 seconds left on the clock.

<img src="../assets/server-timeline.svg" width="100%" alt="Example timeline. A player returns after 20 seconds, leaves at 30 seconds, and the server stops at 60 seconds.">

## Checking for a returning player

The [heartbeat handler](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/web/server.js#L736-L756) cancels the countdown when a player returns. When the [timer fires](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/web/server.js#L653-L676), the web app looks up the server again and checks the latest player count before stopping it.

The [web test](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/web/tests/server.test.js#L303-L348) uses a [25-millisecond grace period](https://github.com/Korrizits/RBLX-CLONE/blob/5fbde2acfe005651cea1a86f377c69ee8ac9d816/web/tests/server.test.js#L23-L29). It reports two players, then zero, and checks that the empty server disappears from the listing. The test runs without launching the Windows game client.

<details>
<summary>Run the game lifecycle test</summary>

From the RBLX-CLONE repository with the web dependencies installed, run the following command.

```sh
cd web
node --test --test-name-pattern="games can be published" \
  tests/server.test.js
```

</details>

[See the change](https://github.com/Korrizits/RBLX-CLONE/commit/ca6b0dc33b0d657e238b22754d0e5f0e5d61165d) · [Web server setup](https://github.com/Korrizits/RBLX-CLONE/blob/main/web/README.md)

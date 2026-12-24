<!-- The banner and button are drawn by art/ in github.com/ZacharySF/ZacharySF. -->
<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="contemporary: play the hand, then see the math. You hold the ace and king of spades, and the flop brings the queen and seven of spades and a two of diamonds: a flush draw. Below, a dithered teal curve is the price of a call, how often you have to win, rising from 25% for a half-pot bet to 33% for the pot and 40% for twice the pot. A dashed line marks your draw, which gets there by the river 35% of the time, crossing the curve just past a pot-sized bet."></picture>
</p>

<p align="center">
  A little poker room for learning probability.<br>
  Play a hand, work out what a call should cost, then see where the number came from.<br>
  It runs in your browser, with no account and no real money.
</p>

<p align="center">
  <a href="https://zacharysf.github.io/contemprorary/"><b>Open it</b></a> ·
  <a href="https://zacharysf.github.io/contemprorary/#/learn">The course</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#how-its-checked">How it's checked</a> ·
  <a href="#reference">Reference</a>
</p>

## What it is

Probability is usually taught with coins and urns, and nobody has ever cared about an urn. A poker hand asks the same questions with something riding on the answer: what are the chances, what is that worth, and is this a good price?

So this one deals you in. There's a coach beside the table and a 53-lesson course behind it, and **whenever the coach gives you a number, it shows how it got there**:

<img src="docs/screenshots/readme/practice.webp" width="100%" alt="A practice hand on a starry navy table: you hold the two and ten of hearts before the flop, the bot across from you has its cards face down, and Fold and Call 5 wait below. Beside the table the coach shows 34.68% equity and works out the pot odds in three steps: 15 chips in the pot, plus the 5 you'd call, so you need 25%.">

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/readme/lobby.webp" width="100%" alt="The lobby: the word play in wide thin type, buttons for a practice seat, the six-player table and the tournament, and the lounge artwork behind them."><br><b>Take a seat.</b> One opponent or five, or a six-player tournament with rising blinds.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/readme/course.webp" width="100%" alt="The course contents: chapters from Probability from one deck to Preflop matchups down the side, with chapter 1 open."><br><b>Start from fractions.</b> The course builds up to expected value, ranges and game theory.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/readme/lesson.webp" width="100%" alt="A step in lesson 12.2: with 150 in the pot, 50 to call, a rake of 4 and a one-in-four share, the expected value is worked out line by line to minus 1 chip."><br><b>One step at a time.</b> Definitions come before symbols, and you get to think before you see the answer.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/readme/tools.webp" width="100%" alt="The equity tool after 100,000 simulated boards: a pair of aces against a pair of kings wins 82.25% of the time, ties 0.54% and loses 17.21%."><br><b>Try your own hand.</b> Change a range, count every way it can end, or simulate it and compare.</td>
  </tr>
</table>

<p>
  <a href="https://zacharysf.github.io/contemprorary/"><picture><source media="(max-width: 600px)" srcset="docs/assets/open-phone.svg"><img src="docs/assets/open.svg" width="512" alt="Open the poker room, in your browser, no account"></picture></a>
</p>

<br>

## How it works

**You play a hand.** Blinds come out of the stacks, bets go into the pot, and the chips move as you'd expect. You see your cards and the bots see theirs. No bot ever gets to look at someone else's.

**The coach does the sums with you.** _Pot odds_ explains what a call costs and which pots you can actually win. _Equity_ shows how wins and split pots become an estimate. _Last decision_ remembers what you did and what it thought at that moment. If it hadn't finished thinking, the move isn't graded.

**The course explains the rest.** It has 53 lessons in chapters 0 to 25, from the rules of the game through combinations, outs, conditional probability and expected value to ranges, inference and game theory. [Lesson 12.2](https://zacharysf.github.io/contemprorary/#/learn/12-2) is about the picture at the top, the price of a call: what you can win, what it costs you, and why you subtract the call only once. The 35% in that picture counts both cards to come, so it only fits when nobody bets again.

**Drills and tools are for practice.** Short sets of questions, and tools for equity, runouts, bankrolls, tournament value and Kelly bets.

Press **F** for fullscreen. Click the lounge photo to change the colours, or make clubs green and diamonds blue.

<br>

## Good to know

- The bots aren't perfect. They try a few moves, guess what you might hold, and pick whichever looks like it wins the most chips. Sometimes that's the wrong move.
- The coach guesses too. It knows your cards and the shared ones, guesses at everyone else's, and can't tell what gets bet later. A small difference may just be luck.
- A tournament is one table of six, 2,000 chips each, 30 seconds a move, rising blinds and no coach. You're out when your chips are. You see the house rules before you start.
- If you leave or reload mid-hand, that hand is gone, and so is a tournament or a quiz. Finished hands and your place in the course are saved.
- You only see other people's cards at a showdown. After a hand you can turn the rest face up to study, and the bots never learn from it.
- It's you against bots. There's nobody else at the table, and no real money.

<br>

## Run it

Use Node 24.

```sh
git clone https://github.com/ZacharySF/contemprorary.git
cd contemprorary
npm ci
npm run dev
```

Open the address Vite prints.

<details>
<summary><b>Where each page is</b></summary>

| Section         | Route               |
| --------------- | ------------------- |
| Play            | `#/play`            |
| Tournament      | `#/play/tournament` |
| Course          | `#/learn`           |
| Pot-odds lesson | `#/learn/12-2`      |
| Drills          | `#/arcade`          |
| Tools           | `#/lab`             |
| Progress        | `#/stats`           |

</details>

<br>

## How it's checked

The slow verifier counted all **133,784,560** seven-card combinations, and compared another million seeded hands with an independent evaluator. The regular tests go through all 2,598,960 five-card hands every time.

On September 30, 2026 the audit passed 119 unit tests and 82 browser checks on desktop and phone layouts, with 99.22% of the engine's statements covered. Those are checks on the arithmetic. How the bots play is still a guess. The [audit](docs/MATH_AUDIT.md) matches the course to its tests and lists the limits.

<details>
<summary><b>Run the checks</b></summary>

```sh
npm run coverage
npm run typecheck
npm run lint
npm run build
npx playwright install chromium
npm run test:smoke
node scripts/contrast-check.mjs
npm run verify:7card
```

Pushes to main run GitHub Actions checks and deploy Pages after they pass. CI runs coverage and browser tests; the slower seven-card verifier is a separate local command. [Recorded benchmarks](docs/BENCHMARKS.md) include their dates and hardware; they were not rerun for this documentation update.

</details>

<br>

## Reference

Svelte 5, TypeScript and Vite. The lessons are Markdown with Svelte in it, the poker math is plain TypeScript with no page attached, and the heavy experiments run in workers, away from the page.

<details>
<summary><b>Shuffles you can repeat</b></summary>

The seeded `xoshiro128**` generator makes experiments reproducible. Bounded draws use rejection sampling; deals use Fisher–Yates without replacement. New seeds come from browser crypto outside the engine. This is reproducible randomness, not a cryptographic game server.

Practice commits a SHA-256 hash before dealing and reveals the seed afterward. Saved hands include actions for replay. Analysis uses separate derived seeds. This helps inspect a local hand; it isn't protection against someone controlling their own browser.

</details>

<details>
<summary><b>Read more</b></summary>

| About                              | Where                                             |
| ---------------------------------- | ------------------------------------------------- |
| Every lesson and what it teaches   | [Curriculum](docs/CURRICULUM.md)                  |
| What was tested, and what wasn't   | [Math and test audit](docs/MATH_AUDIT.md)         |
| How it's put together              | [Architecture](docs/ARCHITECTURE.md)              |
| What's done and what's left        | [Roadmap](docs/ROADMAP.md)                        |
| Speed, with dates and hardware     | [Benchmarks](docs/BENCHMARKS.md)                  |
| More desktop and phone screenshots | [Screenshots](docs/screenshots/release/README.md) |
| Working on it with an agent        | [Working agreement](AGENTS.md)                    |

</details>

<details>
<summary><b>Credits</b></summary>

Code is [MIT licensed](LICENSE), copyright Zachary Finley-Stubbs. Playing cards are adapted from Byron Knoll's public-domain Vector Playing Cards; see the [card credits](public/cards/LICENSE.md). Fonts are self-hosted, with license files alongside the assets.

The lounge collage and character drawing were supplied as visual references. Their original artists weren't identified; they are not claimed as project-original or public-domain artwork. [Artwork notes](public/art/lounge/README.md).

The displayed name is contemporary. The GitHub repository and Pages URL keep the spelling `contemprorary`.

</details>

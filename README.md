# C & N logical

**Crack a hidden four-digit number using logic alone. A browser version of the pen-and-paper game known internationally as Bulls and Cows.**

**[Play it](https://catalinprodan87-hash.github.io/cnlogical/)** · phone and desktop · nothing to install

![The start screen and a match against the computer on Hard](docs/screenshots/game.png)

## How to play

The secret number has four different digits and never starts with 0. After each guess you get two clues:

- **C**: right digit, right place
- **N**: right digit, wrong place

For example, if the number is `5837` and you guess `2874`, you get **1C 1N**: the 8 is in place, the 7 is in the number but somewhere else.

## Three ways to play

- **Single player**: find the number in as few guesses as you can.
- **Against the computer**: you each hide a number and race to find the other's. Both get the same number of turns, so a draw is possible.
- **Challenges**: take over a game already in progress, or start with one or two digits revealed, and finish within a set number of guesses.

## How the computer thinks

It keeps a list of every number that still fits the clues it has received. There are 4,536 possible numbers at the start.

| Level | What it does |
| --- | --- |
| **Hard** | Always guesses a number that fits all the clues so far |
| **Medium** | Ignores the clues on about 1 guess in 5 |
| **Easy** | Ignores the clues on more than half of its guesses |

It never looks at your number to choose a guess; it only uses the clues.

## Tech

One HTML file with plain JavaScript and CSS: no framework, no libraries, no build step. Sounds are generated in the browser. To run it, download [`index.html`](index.html) and open it.

## Licence

[MIT](LICENSE), © 2026 Catalin Prodan.

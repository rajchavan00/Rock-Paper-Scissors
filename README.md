# Rock Paper Scissors

Play against a computer that looks for patterns in recent moves, or pass the device between two players. Choose a best-of-three, five or seven match. Ties replay the round.

[![Illustration of the game interface](interface-preview.svg)](index.html)


## Project brief

- **Objective** — Build a browser game with a two-player mode and a computer opponent.
- **Why it matters** — A short game makes it easy to experiment with state, feedback and opponent behaviour.
- **Approach** — Track match wins separately from ties and use recent moves as one input to the computer's choice.
- **End goal** — Make a full match easy to start, play and finish on one device.

## Play locally

```bash
git clone https://github.com/rajchavan00/Rock-Paper-Scissors.git
cd Rock-Paper-Scissors
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). No build step is required.

## Try a pattern

Play rock after every loss for a few matches. Then vary your moves. The [computer opponent](house.js) mixes past behaviour with randomness, so one round tells you little about its strategy.

## Check the game

- Choose best of three. Two wins should end the match.
- In two-player mode, choose the same gesture twice and check that neither score increases.
- Mute the sound and start another round. The visual result should still appear.

[Game controls](app.js) · [Sound effects](audio.js) · [Styles](styles.css) · [Apache License 2.0](LICENSE)

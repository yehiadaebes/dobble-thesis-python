# Dobble and projective planes in Python

In the card game Dobble, any two cards share **exactly one** picture. This project builds card sets with that property and checks that they work. The code comes from my master's thesis in mathematics (King's College London, 2022).

![Grid showing which of 13 pictures appear on each of 13 cards](docs/images/incidence_matrix.png)

*An order 3 game: 13 cards with 4 pictures each. Pick any two rows, and they share one blue square.*

## The idea

A Dobble game is a **projective plane**, where cards are lines and pictures are points. For a game of order `N`:

- each card has `N + 1` pictures
- there are `N² + N + 1` cards, and the same number of pictures

The real game has 8 pictures per card, which is order 7. That allows 57 cards, although the shop version includes only 55.

## What the code does

| Step | What it does |
| --- | --- |
| `proj(N)` | Builds the full list of cards for order `N` |
| `inci(N)` | Turns the cards into a grid of 0s and 1s, called an incidence matrix |
| Final cell | Compares every pair of cards and lists any that do not share exactly one picture |

For example, `proj(2)` gives 7 cards with 3 pictures each. The first three are `[1, 2, 3]`, `[1, 4, 5]` and `[1, 6, 7]`.

## Run it

You need Python 3.10 or later.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Dobble.ipynb
```

Select **Run > Run All Cells**. To try another size, change `N = 7` in the last cell.

## Which orders work

I ran the check for every order from 2 to 13:

| Order | Result |
| --- | --- |
| 2, 3, 5, 7, 11, 13 (primes) | Works |
| 4, 8, 9 (prime powers) | This method fails, although valid games do exist |
| 6, 10 | Fails, and no valid game exists |
| 12 | Fails, but whether a valid game exists is still an open question |

The thesis suggested the method should also work for prime powers, and invited readers to look for a counterexample. **Order 4 is one.** The method uses ordinary remainder arithmetic, which only behaves as needed when `N` is prime. Prime powers need finite field arithmetic instead, which would be the natural next step.

## Files

```text
notebooks/   the code
thesis/      the section of the thesis that explains it (PDF)
docs/        image used on this page
```

Licensed under the [MIT License](LICENSE).

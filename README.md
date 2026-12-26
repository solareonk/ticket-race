# ticket-race

A model-checked ticket sale race, written in [Blood](https://github.com/anomalyco/blood).

Two buyers go for the same ticket. The model runs every possible order of events against two ways of
selling: one trusts the count the buyer saw earlier, the other checks it at the moment of sale.

```text
stock 1, buyers 2

stale    FAIL  oversold
  1. Alice sees 1 left
  2. Bob sees 1 left
  3. Alice buys (sold 1, left 0)
  4. Bob buys (sold 2, left 0)

checked  PASS  12 states explored

order    paid within the 600s window
```

## Usage

Requires Blood 0.0.23.

```sh
blood run
blood test
```

## Rules

| Rule | Violated when |
|---|---|
| `oversold` | More tickets are sold than were in stock |
| `miscounted` | Sold and remaining tickets don't add up to the stock |
| `undersold` | Both buyers are done, but a ticket that could be sold wasn't |

## Layout

| File | Contents |
|---|---|
| [`box_office.blood`](box_office.blood) | The two ways of selling |
| [`model.blood`](model.blood) | States, actions and rules |
| [`report.blood`](report.blood) | Readable traces |
| [`order.blood`](order.blood) | Payment window, tested with a fake clock |

## Scope

The result covers this model: two buyers, and a stock of 0 to 3 in the tests. It assumes that checking
and selling happen as one step, which a real system has to guarantee, for example with a database
transaction.

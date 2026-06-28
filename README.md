# SR Latch

An **SR latch** is the simplest memory element — it **remembers one bit**. It has two inputs,
**S** (set) and **R** (reset), and two outputs, **Q** and **Q̄** (always opposite). Once set or
reset, it *holds* that value even after the inputs go back to 0. This is the first step from
logic gates (which only react) to memory (which remembers).

### Symbol

<img src="images/symbol.png" width="300">

### Truth table

| `S` | `R` | `Q` (next) | meaning |
|:---:|:---:|:----------:|:--------|
| 0 | 0 | `Q` (unchanged) | **hold** (remember) |
| 1 | 0 | 1 | **set** |
| 0 | 1 | 0 | **reset** |
| 1 | 1 | – | **forbidden** (don't use) |

---

## How it is built

> Two **NOR gates cross-coupled** — each gate's output feeds back into the *other* gate's input.

<img src="images/circuit.png" width="640">

- **Top NOR:** `Q = NOR(R, Q̄)`
- **Bottom NOR:** `Q̄ = NOR(S, Q)`

That feedback loop is the whole trick: the two gates hold each other in a stable state, so the
bit stays put.

How it works:

- **S = 1, R = 0 → Set:** the bottom NOR is forced to `Q̄ = 0`, which (with R = 0) lets the top
  NOR output `Q = 1`. The loop now holds `Q = 1`.
- **R = 1, S = 0 → Reset:** the top NOR is forced to `Q = 0`, and the bottom NOR outputs
  `Q̄ = 1`. The loop holds `Q = 0`.
- **S = 0, R = 0 → Hold:** neither gate is forced, so the loop keeps whatever it last had —
  **this is the memory.**
- **S = 1, R = 1 → Forbidden:** both outputs would be forced to 0 (so `Q` and `Q̄` are no longer
  opposite), and the final state is unpredictable when you release. Never drive both high at once.

---

## Building it on a breadboard

This has **no parts of its own** — it's just **two finished NOR-gate boards cross-coupled.**
Build the NOR gate twice, then wire each board's output back into the *other* board's free input:

<img src="images/wiring.png" width="760">

| Block | Build guide | Its inputs | Its output |
|:------|:------------|:-----------|:-----------|
| **NOR board 1 (top)** | [nor-gate](https://github.com/mrmhmdalmalki/nor-gate) | `R` and **Q̄** (from board 2) | `Q` |
| **NOR board 2 (bottom)** | [nor-gate](https://github.com/mrmhmdalmalki/nor-gate) | `S` and **Q** (from board 1) | `Q̄` |

Both boards share the **same +5 V rail and GND**.

Quick test (use two SPDT switches for `S` and `R` so they're never floating):
- Flip `S` to 1 briefly, back to 0 → `Q` stays **1** (the output LED stays on). It remembered.
- Flip `R` to 1 briefly, back to 0 → `Q` stays **0**. It remembered the reset.
- That "stays" *is* the memory.

> Tip: the output LED already on each NOR board doubles as your `Q` / `Q̄` indicator — you can
> literally watch the bit being stored.

---

## Components

An SR latch is two NOR gates, each already built from transistors in this project:

| Block | Folder | Transistors |
|:------|:-------|:-----------:|
| NOR | [`nor-gate`](https://github.com/mrmhmdalmalki/nor-gate) | 2 × 2N3904 + 2 × 2N3906 |
| NOR | [`nor-gate`](https://github.com/mrmhmdalmalki/nor-gate) | 2 × 2N3904 + 2 × 2N3906 |

**Total: 4 × 2N3904 + 4 × 2N3906**, plus each board's resistors and LEDs.

---

## Standards and references

- *SR latch (NOR)*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Flip-flop_(electronics)#SR_NOR_latch)).
- M. M. Mano, *Digital Design*, Pearson (latches and flip-flops).
- T. L. Floyd, *Digital Fundamentals*, Pearson.
- Gate symbols: IEEE Std 91-1984 ([standards.ieee.org](https://standards.ieee.org/ieee/91_91a/241/)).

---

## Regenerating the diagrams

```bash
pdflatex circuit.tex
pdflatex symbol.tex
pdflatex wiring.tex
pdftoppm -png -r 400 circuit.pdf images/circuit
pdftoppm -png -r 400 symbol.pdf  images/symbol
pdftoppm -png -r 400 wiring.pdf  images/wiring
```

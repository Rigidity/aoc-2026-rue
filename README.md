# Advent of Code 2026 in Rue

Solutions to [Advent of Code 2026](https://adventofcode.com/2026) puzzles, written in [Rue](https://github.com/xch-dev/rue), a typed language that compiles to CLVM (the Chia Lisp virtual machine).

## Layout

| Path | Contents |
| --- | --- |
| `Rue.toml` | Project config: compiler version (0.13.1), the `puzzles` entrypoint, and formatter settings |
| `puzzles/utils.rue` | Shared helpers: `parse_numbers`, `min`, `max` and `sort_desc`, with tests |
| `puzzles/day_N.rue` | One file per day, with the puzzle input inlined as a string |

Each day exports two functions: `day_N_example`, which runs on the example input, and `day_N`, which runs on the real input. Both return `(part_1, part_2)`.

## Running

Install the Rue CLI (`cargo install rue-cli`), then from the repo root:

```sh
# Run the tests
rue test

# Compile one day's solution to CLVM and run it
rue debug "$(rue build -e day_1)"
rue debug "$(rue build -e day_1_example)"

# Format the sources
rue fmt
```

`rue debug` prints the result as a CLVM pair, `(part_1 . part_2)`.

## Progress

| Day | Part 1 | Part 2 |
| --- | --- | --- |
| [1](puzzles/day_1.rue) | ✅ | ✅ |

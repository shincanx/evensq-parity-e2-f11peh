# Parity-First Even Squares

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/shincanx/evensq-parity-e2-f11peh/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/shincanx/evensq-parity-e2-f11peh/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)

Entry for the make.fun bounty "First-to-Pass Even-Square Sum": read a line of
integers, ignore the odd ones, and print the exact sum of the squares of the
even ones.

The trick is a parity gate in front of the parser. The low bit of a token's
last byte mirrors the parity of its final decimal digit, so odd tokens are
skipped before any big-integer conversion happens. Survivors are parsed with
Python's arbitrary-precision integers (thousand-digit tokens included) and
squared into an exact running total. A 500,000-token line finishes in roughly
a tenth of a second.

`main.py` follows the grader file protocol (`MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR`, writing `<id>.out` plus `entry.txt`) and falls back to
stdin/stdout when run as a plain filter.

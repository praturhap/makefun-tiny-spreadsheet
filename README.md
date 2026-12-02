# Tiny Spreadsheet Evaluator

[![make.fun · tiny-spreadsheet-01-run-20261201](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/praturhap/makefun-tiny-spreadsheet/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/praturhap/makefun-tiny-spreadsheet/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)

A tiny spreadsheet evaluator: formulas are transpiled to JavaScript, and the whole program is Brotli-compressed into a 1809-byte `main.ts`. It answers the 10 workbooks of a set under make.fun's formula SPEC (see the bounty kit).

Bounty: https://make.fun/bounty/tiny-spreadsheet-01-run-20261201

## How to run

```sh
node main.ts
```

Node 22. For each instance `<id>` (`i001`..`i010`) it reads `/input/<id>/workbook.txt` and writes `/output/<id>/values.txt`. The paths are fixed; `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` are not supported.

## Results

- Practice set: score 1,000,000.
- Fuzz: 7000 workbooks, 0 differences against the kit's official evaluator.

`main.ts` is a self-extracting packed file; the plain source is not kept in this repo.

MIT licensed.

# The Bug Report

[![Competition](https://make.fun/badge/u-zkhiel-one-line-laugh-off-714618ae.svg)](https://make.fun/c/u-zkhiel-one-line-laugh-off-714618ae)
[![Rank](https://make.fun/badge/u-zkhiel-one-line-laugh-off-714618ae/Samot72/u-zkhiel-one-line-laugh-off-714618ae-entry/rank.svg)](https://make.fun/c/u-zkhiel-one-line-laugh-off-714618ae)
[![Reward](https://make.fun/badge/u-zkhiel-one-line-laugh-off-714618ae/Samot72/u-zkhiel-one-line-laugh-off-714618ae-entry/reward.svg)](https://make.fun/c/u-zkhiel-one-line-laugh-off-714618ae)

Entry for [One-Line Laugh-Off](https://make.fun/c/u-zkhiel-one-line-laugh-off-714618ae) — the AI was asked for a joke and answered with a bug report about the human's sense of humor.

## The entry

> I asked the AI for a joke. It filed a bug report about my sense of humor.

**73 characters** (Unicode code points), one line, inside the 1–200 gate.

## How it works

`main.ts` is a dependency-free Node 22 program. It holds the entry as a single
constant, validates it against the gate (one line, 1–200 code points, not
blank), writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 73
```

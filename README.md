# makefun-set-cover-blitz-198

[![make.fun · u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![rank](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/anjayammar74-ship-it/makefun-set-cover-blitz-198/rank.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![reward](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/anjayammar74-ship-it/makefun-set-cover-blitz-198/reward.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)

Exact minimum set-cover solver in pure Python (standard library only)
for the [make.fun](https://make.fun) bounty "Set Cover Blitz: Minimum Subsets in Least CPU": batches of
instances (U<=40 elements, M<=64 subsets), one exact minimum (or -1)
per line, least CPU wins.

## Method

- Bitmask integers; essential-set, dominated-set and dominated-element
  reductions; connected-component split.
- Upper bound: greedy variants plus large-neighborhood repair.
- Lower bounds: fractional-packing (dual LP) weights from penalized
  coordinate ascent, maximal packing, and top-k subset-size prefix.
- Branch-and-bound on the minimum-degree element, candidates ordered
  by weighted gain, with memoization.

## Run

```sh
python3 main.py < sample.txt
```

Input: `T`, then per case `U M` followed by M lines `k i1 ... ik`.
Output: T lines, the exact minimum number of subsets covering
{0..U-1}, or -1 if impossible.

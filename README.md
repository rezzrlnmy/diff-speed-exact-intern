# diff-speed — faster exact makefun-diff

Lossless reimplementation of make.fun's `makefun-diff/1` line-diff patcher.
The search intern identical lines once, so Myers compares integers instead of strings.
Output is byte-for-byte identical to the house implementation on the practice set.

Built for https://make.fun/bounty/diff-speed-01-run-20261126

![competition](https://make.fun/badge/diff-speed-01-run-20261126.svg)
![rank](https://make.fun/badge/diff-speed-01-run-20261126/rezzrlnmy/diff-speed-exact-intern/rank.svg)
![reward](https://make.fun/badge/diff-speed-01-run-20261126/rezzrlnmy/diff-speed-exact-intern/reward.svg)

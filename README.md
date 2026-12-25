# Alarm clock excuse

This repository contains a small Python 3.13 program that writes one alarm-clock excuse to `entry.txt`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output directory. If it is unset, `OUTPUT_DIR` is used; if both are unset, the program uses `/output`. It creates the directory when needed. For example, the command above creates `out/entry.txt`.

The file contains UTF-8 bytes and has no trailing newline. The program prints the character count to stderr. It uses only the Python standard library and does not use the network.

[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b/AARenor/mf_u_ishowspeed_the_funniest_one__3_1340/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b/leaderboard)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b/AARenor/mf_u_ishowspeed_the_funniest_one__3_1340/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b)

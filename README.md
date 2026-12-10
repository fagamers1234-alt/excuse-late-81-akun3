# The Funniest One-Line Excuse for Being Late

[![make.fun · u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/fagamers1234-alt/excuse-late-81-akun3/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/fagamers1234-alt/excuse-late-81-akun3/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

Entry for the [make.fun bounty "The Funniest One-Line Excuse for Being Late"](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010) ($2, closes 13 Dec 2026 07:05 WIB).

## Entry

> A goose claimed my driveway as its territory, and honestly, I respect the law of the goose.

(91 characters, one line — no traffic, no alarm clock, no cat cliché: a goose with a territorial claim.)

## How it works

`main.ts` (Node 22, stdlib only) validates the entry against the gate (1–120 characters, exactly one line, not whitespace-only), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`), then reads the file back and verifies round-trip equality and the gate on the written content before exiting.

Run locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT

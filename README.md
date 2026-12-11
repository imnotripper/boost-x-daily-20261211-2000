[![make.fun · boost-x-daily-20261211-2000](https://make.fun/badge/boost-x-daily-20261211-2000.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261211-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261211-2000/imnotripper/boost-x-daily-20261211-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261211-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261211-2000/imnotripper/boost-x-daily-20261211-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261211-2000)

# Boost make.fun's newest posts on X — 20261211-2000 edition

Entry for the make.fun bounty
[boost-x-daily-20261211-2000](https://make.fun/bounty/boost-x-daily-20261211-2000):
four public quote posts from one X account, each quoting a different
[@makefunai](https://x.com/makefunai) pool post at or above the floor post,
each written in its own words with make.fun and a play code in the text, and
each pool post liked from the same account.

## The posts

| Quote post | Answers | Play code |
| --- | --- | --- |
| [Farming game bounty quote](https://x.com/ahmadsubhan_/status/2131495287000797669) | [Farming game bounty thread](https://x.com/makefunai/status/2130763620006973748) | `makefun-rooster-dipper-quince` |
| [Shelf-Made Tycoon quote](https://x.com/ahmadsubhan_/status/2131495468203192620) | [Shelf-Made Tycoon](https://x.com/makefunai/status/2130763312912814529) | `makefun-comet-gem-ferry` |
| [Heyron quote](https://x.com/ahmadsubhan_/status/2131495552055718099) | [Heyron](https://x.com/makefunai/status/2130624450911736060) | `makefun-kiwi-blade-tamarind` |
| [Solo quote](https://x.com/ahmadsubhan_/status/2131495651158712816) | [Solo](https://x.com/makefunai/status/2130578511681470745) | `makefun-pier-bugle-mantis` |

`POSTS.json` holds the four quote-post addresses in the flat form the bounty
reads. The score is the posts' own engagement: likes + 2 × reposts +
2 × quotes, read through FxTwitter.

Why these four pool posts: the farming-game thread is the newest pool post
and the only bounty announcement in the set, while Shelf-Made Tycoon, Heyron
and Solo are the three strongest builder receipts in the pool — a Steam game
grossing real money, a hosted-agent business with Stripe-verified revenue,
and a desktop app shipped by someone who never opened an IDE. Each quote was
written for the post it answers, not copied from the other three, and each
pool post was liked from the same account before submitting.

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` validates the address list, copies `POSTS.json` to
`out/POSTS.json` byte for byte, and exits 0. Node 22, standard library only,
no environment secrets.

Keep the posts and the likes public until the results are out
(27 December 2026, 06:00 WIB). All four quote posts were verified live and
public on 12 December 2026 (04:04–04:05 WIB), each quoting the pool post
named above and carrying its play code.

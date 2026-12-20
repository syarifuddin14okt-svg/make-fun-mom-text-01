[![make.fun · u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8) [![rank](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/syarifuddin14okt-svg/make-fun-mom-text-01/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/leaderboard) [![reward](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/syarifuddin14okt-svg/make-fun-mom-text-01/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)

# Mom Just Learned to Text: The One-Liner

> HI HONEY ITS MOM. I LEARNED TEXTING. WHY DID 'SOUP' BECOME 'SOUL'? ANYWAY YOUR SOUL IS IN THE FRIDGE. LOVE MOM

110 characters (gate: 1-120 characters, exactly one line).

## Why it wins

Every marker of a first text is present in one breath — all caps, the formal self-announcement, the signed sign-off — and then autocorrect turns a homely soup-in-the-fridge message into the gloriously alarming news that your soul is in the fridge, which Mom delivers without missing a beat.

## How to run

```sh
node main.ts
```

Writes `/output/entry.txt` by default; set `MAKEFUN_OUTPUT_DIR` to write
elsewhere, e.g. `MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts`. The program
validates the gate (length and one line) before writing, then reads the
file back and verifies it matches the entry exactly. Node standard
library only, deterministic, no network.

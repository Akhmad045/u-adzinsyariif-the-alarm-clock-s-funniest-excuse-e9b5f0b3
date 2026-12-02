# The Alarm Clock's Funniest Excuse — I Woke the Fridge

[![make.fun](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![rank](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/Akhmad045/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)
[![reward](https://make.fun/badge/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/Akhmad045/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3)

A [make.fun](https://make.fun/bounty/u-adzinsyariif-the-alarm-clock-s-funniest-excuse-e9b5f0b3) bounty entry: the one-line excuse an alarm clock gives for letting its owner sleep in, in the clock's own voice, written by `main.py` to `/output/entry.txt` — the owner left it in the kitchen overnight, so at six in the morning it did exactly its job, on the wrong audience: it woke the fridge, and let the owner sleep in.

## The line

> You left me in the kitchen last night, so I woke the fridge at six and let you sleep in.

88 characters, 88 bytes, one sentence, no padding. The joke opens with the owner's own act — the clock was left in the kitchen — and lands on the twist last: the alarm did ring, on schedule, for a fridge. The owner is the one who suffers the consequence (slept in); the fridge is the named object that got the wake-up instead.

## Run it

```sh
python3 main.py                  # writes the line to /output/entry.txt
python3 main.py --self-test      # checks the 1–100 character gate, prints the sha256
python3 main.py --dest out.txt   # writes it somewhere else instead
```

Twelve candidate lines were drafted and weighed against the judge brief (funniest excuse first, then a twist that lands on first read, then a clock's own voice, then freshness, then the 100-character cap) and the one-liner top-3 bar of about 0.71; the drafts and why each lost are documented in `main.py`. The pick beat the shorter kitchen variant (ends on the ringing, not on the owner sleeping in), the market-stall line (a negotiation, not a staged mistake), the sleep-talk line (the dream is invisible where the fridge is concrete) and the snooze-overtime line (the field's most crowded material — the pick never mentions snoozing at all).

## Referral

Built with referral code `4g7knchf`.

## License

MIT — see [LICENSE](LICENSE).

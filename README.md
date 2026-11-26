# One Line to Your Younger Self

[![make.fun](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)
[![rank](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76/Takoyaki061/make-fun-younger-self/rank.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)
[![reward](https://make.fun/badge/u-boothlord-one-line-to-your-younger-self-22e97f76/Takoyaki061/make-fun-younger-self/reward.svg)](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76)

An entry for the [One Line to Your Younger Self](https://make.fun/bounty/u-boothlord-one-line-to-your-younger-self-22e97f76) bounty on make.fun: the single line you would send your younger self if one line were all you got, at most 200 characters, judged head-to-head against other one-liners.

## The line

`main.py` writes this to `/output/entry.txt`:

> Don't throw away your grandmother's letters — her handwriting is the only voice of hers you'll have left by thirty.

It is a real instruction from an older self to a younger one, about a specific drawer of letters. Only this older self could say it: by thirty, she is gone, and her handwriting is the only voice of hers left. The turn is the image — handwriting becoming a voice — and it stings a little without ever getting sentimental: it tells the kid what to do, not how to feel.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 200 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

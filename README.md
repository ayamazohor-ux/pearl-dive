# Pearl Dive

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Play it: https://ayamazohor-ux.github.io/pearl-dive/

Three open questions a day, the same for everyone. Any right answer counts, and the rarer it is, the deeper you dive, down to 40 metres. Your dives for the day stay in your browser, and you can copy the result.

## How it uses Pollinations

The model checks each answer and estimates how many people out of 100 would give it. The page turns that estimate into a depth. There is no live crowd, and the game says so.

Players sign in with the `<polli-connect>` button and pay from their own balance. Every request uses `openai/gpt-5.4-nano`, which runs on quest credit.

## Run it

There is no build step. Serve the folder with `python3 -m http.server 8000` and open it. The page is in English and Arabic.

Made for [Pollinations quest #23934](https://github.com/pollinations/pollinations/issues/23934).

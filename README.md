# UniMach

**An Android autoplayer that watches your screen, figures out the game, and taps and swipes for you.**

### [⬇ Download UniMach.apk](https://github.com/nicerthanbeforealoha-cmyk/UniMach/releases/latest/download/UniMach.apk)

Free · Android 11 or newer · [What's new](https://github.com/nicerthanbeforealoha-cmyk/UniMach/releases/latest) · [Privacy](https://nicerthanbeforealoha-cmyk.github.io/UniMach/privacy.html) · [Report a bug](https://github.com/nicerthanbeforealoha-cmyk/UniMach/issues/new)

> [!IMPORTANT]
> Use UniMach on offline and single-player games, and for practice against bots. Using it in live games against real people is cheating, breaks the rules of online games and chess sites, and can get your account banned.

## How it works

Open a game and press **PLAY** on the small floating chip. UniMach takes screenshots, works out what to do, and taps or swipes for you. Press **STOP** any time.

It plays only in the app you started it in, and pauses while anything else is in front.

## Install

1. Download [UniMach.apk](https://github.com/nicerthanbeforealoha-cmyk/UniMach/releases/latest/download/UniMach.apk) on your phone and open it. Android may ask you to allow installs from your browser or file manager.
2. Open UniMach and tap **Open accessibility settings** under Status.
3. Switch it on: **Settings > Accessibility > Installed apps > UniMach > On**.
4. Go back to UniMach, tap **Pick a game and launch it**, then press **PLAY** on the chip.

**Android says "Restricted setting"?** Go to **Settings > Apps > UniMach > the 3 dots > Allow restricted settings**, then try step 3 again.

UniMach needs the accessibility permission to take screenshots of your game and tap in it. You can switch it off in Android Settings at any time.

## Two brains, you choose

| | Offline bot (default) | AI player |
|---|---|---|
| **Needs** | No key, no internet | Internet and an API key, or your own server such as Ollama |
| **How it plays** | Reads the words on screen, presses Continue / Play / Next / Claim, closes pop-ups and avoids buy and ad buttons | Sends each screenshot to a vision AI you pick, such as Gemini |
| **In a new game** | Spends about 30 seconds working out the controls (joystick, tapping, swiping, holding) | Follows your rules, such as "Match-3 game, make combos, never use boosters", and adapts when something does not work |

## Chess

A built-in engine with an opening book plays against the computer or a bot.

- **Chess only:** touches nothing when there is no board on screen.
- **Coach mode:** only shows you the best move. You play it.

## Good to know

- **No bot wins every game.** UniMach is best in puzzle, card, idle, tap and turn-based games, and weak in fast reflex games.
- **Some apps protect their screen.** Android then gives the bot a black picture, so it cannot read the game. The chip shows "Screen blocked".
- **You can see what it is doing.** The chip says it in a few words, such as "Playing" or "Looking for board", and a debug log shows starts, stops, moves and problems.

## Privacy

- With the offline bot, the game picture stays on your phone.
- In AI mode, screenshots of your screen go to the AI provider you choose.
- When online, the app also checks in with the developer: a random ID, the app version, and the times first and last seen. It sends no screenshots or game data.

The [privacy page](https://nicerthanbeforealoha-cmyk.github.io/UniMach/privacy.html) lists everything UniMach sees and sends.

## Help

Found a bug or have an idea? [Open an issue](https://github.com/nicerthanbeforealoha-cmyk/UniMach/issues/new) with your phone model, Android version and the name of the game. Issues are public, so leave out anything private.

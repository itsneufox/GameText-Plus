# GameText+

English | [Português (Brasil)](README.pt-BR.md)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![SA-MP](https://img.shields.io/badge/SA--MP-✔-green.svg)](https://www.sa-mp.mp/)
[![fixes.inc](https://img.shields.io/badge/fixes.inc-✖-red.svg)](https://github.com/pawn-lang/sa-mp-fixes)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

GameText+ is an include for SA-MP and open.mp that improves the native GameText. It adds new styles, fade effects and format arguments, and works as a drop-in replacement for the native functions.

## Features

- 18 styles: the native ones (0-6) plus 11 custom styles (7-17)
- Fade-in and fade-out effects
- Format arguments (var args) in all GameText functions
- Drop-in replacement for the native GameText functions
- Works with both SA-MP and open.mp

## Requirements

- SA-MP or open.mp
- No fixes.inc. GameText+ replaces the fixes.inc GameText code, so the two are incompatible and fixes.inc has to be removed. The include stops compilation with an error if it finds it.

## Installation

With sampctl:

```bash
sampctl install itsneufox/GameText-Plus
```

Or by hand:

1. Download the latest version of `gametext_plus.inc`.
2. Put it in your project's includes folder.
3. Add this line to your script:

```pawn
#include <gametext_plus>
```

## Usage

GameText+ replaces the native functions, so you don't need to change any code. Some examples:

```pawn
// Normal GameText

GameTextForAll("Infernus", 3000, 7);

GameTextForAll("Los Santos", 3000, 8);

GameTextForPlayer(playerid, "+$50,000", 3000, 11);

GameTextForPlayer(playerid, "-$25,000", 3000, 12);


// With var args

GameTextForAll("Mission Passed!~n~Everyone, get out!", 5000, 15);

GameTextForAll("Follow the damn train, %s!", 5000, 17, "CJ");

GameTextForPlayer(playerid, "Money: $%d", 3000, 13, 999999);

GameTextForPlayer(playerid, "Mission Passed!~n~Respect +%d!", 5000, 15, 1000);

```

### Options

Both defines go before the include.

To have GameText+ override the native GameText styles (0-6) too:

```pawn
#define OVERRIDE_NATIVE_GAMETEXT // This line should be added before including GameText+!
#include <gametext_plus>
```

To disable the fade-in and fade-out effects:

```pawn
#define GTP_DISABLE_FADE // This line should be added before including GameText+!
#include <gametext_plus>
```

### Style reference

[Check the wiki here](https://github.com/itsneufox/GameText-Plus/wiki).

### Test script

`testing/omp/omp_test.pwn` is an open.mp test gamemode that shows off the styles.

| Command | Description |
|---------|-------------|
| `/test` | Opens the style test menu |
| `/stop` | Stops the running test |

## Credits

- @AmyrAhmady - For the idea and the opportunity and also the updated Assembly code
- @Sreyas-Sreelal - For the Assembly code
- @edgyaf - For the textdraw's fader functionality
- @imshooter - For the creation of Style 16
- @Vince0789 - For the creation of Style 17
- @NexiusTailer - For all the improvements on the include itself
- @Y_Less - Original fixes.inc

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

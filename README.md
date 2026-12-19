# Tuicheq Clock for Braiins Deck

A big, edge-to-edge digital clock widget for the [Braiins Deck](https://braiinsforge.com).

![Tuicheq Clock at every widget size](docs/preview.png)

## Install

1. Download **`tuicheq-clock.nar`** from the [latest release](https://github.com/tuicheq/tuicheq-clock-for-braiins-deck/releases/latest).
2. On the Deck, open **Display Widgets → Install Widget**, accept the third-party notice and pick the file.
3. Add **Tuicheq Clock** to a scene.

Keep the Deck on the latest firmware. To update, install a newer `.nar` the same way.

## Sizes

| Size | Layout |
| --- | --- |
| Small (1×1) | hours on top, minutes below, widened to fill the tile |
| Medium (2×1) | `HH:MM` or `HH:MM:SS` in one row, side to side |
| Large (2×2) | hours over minutes (over seconds), stacked |
| Fullscreen | `HH:MM` or `HH:MM:SS` in one row, side to side |

The numerals use Braiins Deck Sans Bold. Its dotted zero stays readable when the small tile widens the figures to fill the area. The other sizes keep the face's own proportions, as large as each size allows.

## Settings

- **Show seconds**: on by default. The small size always shows hours and minutes only.
- **Color**: white, orange, red, green or cyan.
- **Blink separator**: blinks the colons once a second.
- **Timezone**: defaults to the Deck's timezone.

The clock turns red in night mode and follows the Deck's 12/24-hour setting.

## Build from source

The widget builds inside the Deck software, [BraiinsForge/bmc-main](https://github.com/BraiinsForge/bmc-main):

1. Check out the bmc-main tag of the firmware the Deck runs, for example `v26.11`, with its Git LFS files. The Deck runs widgets built against its own SDK or an older one.
2. Run `scripts/package.sh /path/to/bmc-main`. It needs `cargo` and `nix-store`, and writes `tuicheq-clock.nar`.

The script copies `widget/` into the checkout, builds it, and packages it as the Deck's own widget build does. That includes `bmc-wasm-assets extract`, which moves the digit outlines out of the module into `lib/assets/`. Skip it and the Deck installs the widget but refuses to run the module, so no clock appears.

## License

GPL-3.0-or-later, the same as the Braiins Deck software it builds against. See [LICENSE](LICENSE).

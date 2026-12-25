# Draw & Guess

One player draws on a phone, the drawing appears on the TV, and everyone else guesses.

![Draw & Guess](docs/screenshot-1.png)

## What it has

- 113 words in three languages
- A guess in Lithuanian, Russian or English counts, so everyone can play in their own language
- Tells you when your guess is one letter off
- A gallery of all drawings at the end

## Download

Get the file for your computer from [Releases](../../releases/latest).

| Computer | File | How to open |
|---|---|---|
| Windows | `Draw-and-Guess-Windows.exe` | Double-click. If Windows warns you, choose "More info", then "Run anyway". Allow **private networks** when the firewall asks |
| Mac with Intel, macOS 10.13 or newer | `Draw-and-Guess-mac-intel.zip` | Unzip, right-click, "Open" |
| Mac with Apple chip | `Draw-and-Guess-mac-arm64.zip` | Unzip, right-click, "Open". On macOS 15 or newer allow it in System Settings, Privacy & Security |
| Linux | `Draw-and-Guess-linux.zip` | Unzip and run |

## Play

1. Start the program. The game screen opens in the browser.
2. Show it on the TV with an HDMI cable, or open the address from the program window (it ends in `/tv`) in the TV's browser.
3. Players scan the QR code. Phones must be on the same Wi-Fi. No app and no account needed.

Words are in `web/words.js`; add your own as `lithuanian,russian,english`.

## Build from source

Needs Go 1.20 or newer: `go build`.

## License

[MIT](LICENSE) for the code. The Unbounded and Rubik fonts are under the SIL Open Font License 1.1.

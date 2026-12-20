[![VividQR open source](https://raw.githubusercontent.com/vividqr/.github/main/profile/header.svg)](https://www.vividqr.app/)

## Will it scan?

A café menu goes to print tomorrow. A product catalogue has a different code on every page. A video shows a QR code for three seconds. **Check the final artwork** while you can still fix it.

[Create an editable QR code](https://www.vividqr.app/) · [Check a photo for free](https://www.vividqr.app/qr-code-stopped-working) · [Download qrcheck](https://github.com/vividqr/qrcheck/releases/latest)

### Meet qrcheck

Our open-source Rust CLI finds QR codes in images, PDFs and video. Spot repeated URLs, check contrast and margins, and share a printable report. Scans stay local unless you ask the tool to visit links.

[![qrcheck scans a catalogue, flags a tight margin and locates codes in video](https://raw.githubusercontent.com/vividqr/qrcheck/main/docs/demo.gif)](https://github.com/vividqr/qrcheck)

### Try it on your artwork

```sh
brew install vividqr/tap/qrcheck
qrcheck flyer.png --report review.html
```

Prefer [npm](https://www.npmjs.com/package/qrcheck) or [Cargo](https://crates.io/crates/qrcheck)? Run `npx qrcheck flyer.png` or install with `cargo install qrcheck --locked`.

Images work out of the box. Add Poppler for PDFs or FFmpeg for videos. Video scans sample frames, so short appearances can be missed.

| Project | What you can do |
| --- | --- |
| [qrcheck](https://github.com/vividqr/qrcheck) | Scan a file or folder and export HTML or JSON. |
| [QR Preflight](https://github.com/marketplace/actions/qr-preflight-by-vividqr) | Check artwork in a GitHub Actions workflow. |
| [Homebrew tap](https://github.com/vividqr/homebrew-tap) | Install the CLI on macOS and Linux. |

### Found a code we missed?

[Open an issue](https://github.com/vividqr/qrcheck/issues/new) with your operating system, the output of `qrcheck --version` and a synthetic example. Keep private URLs, Wi-Fi passwords and customer artwork out of public reports.

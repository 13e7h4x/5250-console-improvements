# 5250 console improvements

Nine Linux host patches for [Inmbolmie's 5250 USB converter](https://github.com/inmbolmie/5250_usb_converter). Tested on an IBM InfoWindow II 3486 with an American English Enhanced keyboard, a PS/2 mouse and a Raspberry Pi 5.

**No Teensy reflash is needed.** Firmware, schematics, manufacturing files, board images and the base project's Git history stay upstream. This repository contains the changes, installation instructions, checksums and license notices. The [standalone Codex client](https://github.com/13e7h4x/codex-5250) is optional.

Huge thanks to [@Inmbolmie](https://github.com/inmbolmie) for their effort keeping these terminals usable in the present era.

## What changes

- **Monochrome styling.** The Bash prompt uses high intensity. The enhanced profile carries bold, underline and reverse video from tmux to the display. Field boundaries use blank cells to preserve text.
- **Hardware scrolling.** Patch 9 lets tmux scroll a region in display memory while keeping the rest of the screen in place. A one-line scroll in a 22-row region took about 192 ms, down from 1,272 ms at the same 5 ms polling interval.
- **Display performance.** A 1,600-character transfer took about 0.81 seconds with 5 ms polling, down from 1.61 seconds at 10 ms. The timing measures command queue drain and terminal busy state. CRT scan frequency is unchanged.
- **Keyboard.** The Enhanced PC profile fixes Ctrl/Caps, Ctrl+C, Home, ErInp/End, arrows, Backspace, Delete and Vim editing. F1 through F12 remain application keys.
- **Screens.** F13 through F24 switch among twelve independently authenticated Bash screens sharing a tmux clipboard.
- **Mouse.** Toggle keypad Tab, click the first and last words, then toggle off to copy. Right-click to paste. The highlight follows the selected words.
- **Logout.** Ctrl+Alt+Delete or loss of the terminal link ends all managed console sessions and clears the shared buffers. Save work before disconnecting.

**IBM 3486 contrast tip.** Set the screen contrast below maximum. At maximum
contrast, normal and high-intensity green can look identical. Lower the
contrast until you can see the difference. Leave Extended Display set to OFF.

## Apply to a clean checkout

Run these commands from the same parent directory on Linux with Git installed and your commit identity configured. The patch series targets [upstream revision fbeae56](https://github.com/inmbolmie/5250_usb_converter/tree/fbeae56a80fee50d2944db3423c2aceb34fd2186).

```sh
git clone https://github.com/13e7h4x/5250-console-improvements.git
git clone https://github.com/inmbolmie/5250_usb_converter.git
(cd 5250-console-improvements && sha256sum -c SHA256SUMS)
cd 5250_usb_converter
git switch -c console-improvements fbeae56a80fee50d2944db3423c2aceb34fd2186
git am ../5250-console-improvements/patches/*.patch
git rev-parse 'HEAD^{tree}'
```

Stop if any checksum fails. After application the expected Git tree is
`8e1e541d39b6b0eb09da3befc7c5ecd5c5d5efcf`. Commit IDs may differ because Git records your committer identity. If a patch conflicts, use `git am --abort` before retrying from the pinned revision.

Once applied, read `docs/SETUP.md` in the converter checkout for Linux dependencies, the service configuration and tests. See `docs/PERFORMANCE.md` for measurements and the rollback procedure. Applying patches by itself does not install a service or access the hardware.

## Upgrading from patch 8

If you already applied the first eight patches to a clean checkout, update
the patch repository and verify its checksums. From the converter checkout,
apply only the new patch with `git am ../5250-console-improvements/patches/0009-*.patch`.
Save your work before restarting the managed console service. Restarting
rebuilds terminfo and signs out all 12 screens.

## License and credits

Changes by 13e7h4x, December 2026. The patches and the modified software as a whole are distributed under the [GNU General Public License, version 3](LICENSE), without warranty. Retain the upstream license and the copyright and permission notices in the original source. See [NOTICE.md](NOTICE.md).

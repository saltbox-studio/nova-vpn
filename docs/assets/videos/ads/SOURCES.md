# Nova VPN ad videos: sources and honest notes

These videos show only Nova VPN. No stock footage, no other products, no other VPN apps, no third-party clips.

## Current files (v2 cut)

| File | Format | Length |
| --- | --- | --- |
| `nova-ad-v2-landscape.mp4` | 1920x1080 (16:9) | 30 s |
| `nova-ad-v2-vertical-01.mp4` | 1080x1920 (9:16) | 23 s |
| `nova-ad-v2-vertical-02.mp4` | 1080x1920 (9:16) | 22 s |
| `nova-ad-v2-vertical-03.mp4` | 1080x1920 (9:16) | 23 s |

Poster JPGs with the same names are next to each file. All four new videos show the Nova VPN logo and name, the download link `https://saltbox-studio.github.io/nova-vpn`, the line `Support it: paypal.me/novavpn`, and honest limit text (free volunteer servers, not for banking).

## Earlier files (v1 cut, kept as archive)

| File | Format | Length |
| --- | --- | --- |
| `nova-ad-landscape.mp4` | 1920x1080 (16:9) | 30 s |
| `nova-ad-vertical-01.mp4` | 1080x1920 (9:16) | 20 s |
| `nova-ad-vertical-02.mp4` | 1080x1920 (9:16) | 18 s |
| `nova-ad-vertical-03.mp4` | 1080x1920 (9:16) | 22 s |

## Which shots are real captures, and which are re-created

- **Windows "Not connected" and "Connecting..."**: real captures of the Windows app, from `docs/assets/screenshot.png` and `docs/assets/screenshot-connecting.png`.
- **Windows "Connected"**: re-created from `VPN.cs` on top of the real capture. A live screen recording of the Windows app was not possible in this session because the app asks for Administrator rights (UAC), so this one shot is a reconstruction, not a screen recording. It uses the real app values: title "Connected", hint "Click to disconnect", and the green/teal connected tone.
- **Android "Not connected" and "Connected, Canada"**: re-created from `MainActivity.java`, `Ui.java` and `Aurora.java`. The APK could not run here because there is no Android device or emulator. These are clean UI re-creations, not device captures.
- The country, ping and server text shown in the Windows shots (Canada, Montreal, Quebec, 74 ms, 11 countries) come from the real saved Windows capture. In the new v2 cut, the zoom on the server picker is a magnified crop of that same re-created UI view; it is labelled "Zoom - country + server picker" on screen.

## Audio

The music, whooshes, chimes and tap sounds are synthesized locally by `D:\NovaVPN\ads\source\build_ads.py` and `build_ads_v2.py` with NumPy. No third-party music, samples or voice-over were used.

## Text used in the videos

- 100% free. No account. No signup. No email. No ads. Open source (GPLv2).
- Free volunteer servers. Not for banking.
- Tap the dial. Fastest free server picked for you.
- Flags, ping and search. One tap to pick.

No made-up numbers, reviews or overclaiming words are used. No video says "unlimited" or "no limits".

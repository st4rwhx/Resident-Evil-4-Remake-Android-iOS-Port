# Nightjar Remake: Resident Evil 4 Remake native port for Android

**Nightjar Remake** is an open source project to run **Resident Evil 4 Remake** (RE4R, 2023) natively on **Android**, starting from the game's official iOS release. It is part of the [Nightjar](https://github.com/st4rwhx/Resident-Evil-4-Native-Port) family of native Resident Evil 4 ports.

> **Status: early research. Nothing is playable yet and there is no build to download.**
> You will need your own legally purchased copy of the game. No game code, data or assets are distributed here, and none will be.

## How it works

The iOS release of Resident Evil 4 Remake is already compiled for 64-bit ARM (arm64), the same processor family as modern Android phones. So there is **no CPU emulation**: Nightjar Remake loads the original executable and provides its own implementation of the Apple system libraries the game calls.

- **Loader**: runs the iOS executable (Mach-O, arm64) inside an Android app.
- **System libraries**: UIKit, audio, touch and controllers, on-demand resources.
- **Graphics**: Metal translated to Vulkan.

## Status

| Step | State |
|---|---|
| Inventory of the iOS build (version 1.0.5, arm64) | In progress |
| Loader for the iOS executable on Android | Not started |
| Apple system libraries | Not started |
| Graphics: Metal to Vulkan | Not started |
| Playable build | No |

## Requirements (expected)

A recent high-end Android phone with Vulkan. On iOS, the game itself requires an iPhone 15 Pro class device or newer.

## FAQ

**Is it an emulator?** No. The game's code already runs on ARM; only the Apple system layer is replaced.

**Can I download the game here?** No, and you never will. Bring your own copy.

**What about the GameCube version?** See [Nightjar](https://github.com/st4rwhx/Resident-Evil-4-Native-Port), the native port of Resident Evil 4 (GameCube).

## Credits

Nightjar Remake is by st4rwhx. *Resident Evil* is a trademark of Capcom. This project is not affiliated with or endorsed by Capcom or Apple.

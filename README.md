# Nightjar Remake: Resident Evil 4 (2023) native port for Android

**Nightjar Remake** is an experimental open source project to run the 2023 *Resident Evil 4* remake natively on Android, starting from the game's official iOS release. It belongs to the [Nightjar](https://github.com/st4rwhx/Resident-Evil-4-Native-Port) family of native Resident Evil 4 ports.

**Nothing is playable yet.** The project is at the research stage: there is no build to download.

You will need your own legally purchased copy of the game. No game code, data or assets are distributed here, and none will be.

## Status

| Step | State |
|---|---|
| Inventory of the iOS build (version 1.0.5, arm64) | Started |
| Loader for the iOS executable on Android | Not started |
| Apple frameworks used by the game (UIKit, audio, controllers, on-demand resources) | Not started |
| Graphics: Metal to Vulkan | Not started |
| Playable build | No |

## How it will work

The iOS release is already compiled for 64-bit ARM, the same processor family as modern Android phones. So the game's code does not need to be recompiled: Nightjar Remake will load the original executable and provide its own implementation of the Apple system libraries it calls, with Metal graphics translated to Vulkan.

Expect a recent high-end Android phone to be required: on iOS, the game itself needs an iPhone 15 Pro class device or newer.

## Credits

Nightjar Remake is by st4rwhx. *Resident Evil* is a trademark of Capcom. This project is not affiliated with or endorsed by Capcom or Apple.

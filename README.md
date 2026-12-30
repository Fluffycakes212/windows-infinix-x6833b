# Windows 11 on the Infinix Note 30

<img align="right" width="480" alt="Infinix Note 30 showing the Windows 11 desktop" src="pictures/phone.png" />

**Windows 11 running on a Helio G99 phone, with real graphics acceleration.**

It runs directly on the phone, next to Android: no emulator, no remote desktop.

Only for the Infinix Note 30 (X6833B). It is still early, and there is no download yet.

**[See the full status →](STATUS.md)**

<br clear="right" />

### Dual boot with Morpheus

| Android | Windows 11 |
|---|---|
| Stays on the phone and works as before | Has its own space on the internal storage |

Both start through [Morpheus](https://github.com/Fluffycakes212/morpheus), our boot manager for the Note 30. Starting Windows still needs a PC for now. The goal is to choose Android or Windows right in the Morpheus menu.

### Progress

| ✅ Works | 🟡 Partly | Next |
|---|---|---|
| Desktop, all 8 cores, up to 2.2 GHz | Graphics, touch, dual boot, storage, USB | Faster storage |

10 of 54 features have reached their goal, and 11 more already work in part.

### Pictures

| Start menu | Graphics chip in Task Manager |
|---|---|
| ![Start menu](pictures/start.png) | ![Task Manager](pictures/graphics.png) |

The screenshots were taken on the phone. The picture at the top is a product picture of the Note 30 with a screenshot from the phone placed on its screen.

### Questions

**Can I install it?** Not yet, and there is no release date. Watch this repo for updates.

**Will Windows be included?** No. Windows belongs to Microsoft, so you will need your own copy.

### Credits

This project would not work without these people and projects:

| Who | For |
|---|---|
| [ahsanihlwn](https://github.com/ahsanihlwn) (RennsProject SAN I) | Windows drivers for the MT6789 that our graphics, storage, USB and temperature drivers build on |
| [Project Silicium](https://github.com/Project-Silicium/Mu-Silicium) | The UEFI base |
| [Mesa](https://www.mesa3d.org) and its Panfrost developers | The open-source Mali graphics code |
| [TianoCore](https://www.tianocore.org) and [Project Mu](https://microsoft.github.io/mu/) | The UEFI foundation |

Thanks also to [KSN2redawew](https://github.com/KSN2redawew/WOA-X6833B-Rozen), who works on another Windows port for this phone and whose status list inspired ours.

The full licence texts will come with the first release.

Independent hobby project, not connected to Microsoft, Infinix, MediaTek or ARM.

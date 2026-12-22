# Licenses

This repository records the license terms and upstream notices for third-party
libraries incorporated into CoreXNT. License files are copied from upstream;
when a project supplies its notice inline instead of a separate license file,
the corresponding directory records that notice and links the canonical terms.

| Library | Version | License | Upstream | CoreXNT location |
| --- | --- | --- | --- | --- |
| uACPI | 7.0.0 | MIT | [uACPI/uACPI](https://github.com/uACPI/uACPI) | `kernel/core/acpi/uacpi/` |
| MiniAAC | 1.0.1 | 0BSD | [vgmstream/vgmstream](https://github.com/vgmstream/vgmstream/blob/cd98dc3337de202a7bf641a3e6e718546f1ecb99/src/coding/libs/maac.h) | `usr/libs/miniaac/` |
| minimp3 | commit `8e80fbdd10970cdb93afc9d0f7ce6631537ee787` | CC0 1.0 Universal | [lieff/minimp3](https://github.com/lieff/minimp3) | `usr/libs/minimp3/` |
| minimp4 | commit `06f20cb7a5bb6efd3899eb7e1ff920782cb98392` | CC0 1.0 Universal | [lieff/minimp4](https://github.com/lieff/minimp4/tree/06f20cb7a5bb6efd3899eb7e1ff920782cb98392) | `usr/libs/minimp4/` |
| TinyH264 | commit `524a702b6d98f8b9271238fdda9a064a1e6861e7` | Apache-2.0 | [udevbe/tinyh264](https://github.com/udevbe/tinyh264/tree/524a702b6d98f8b9271238fdda9a064a1e6861e7) | `usr/libs/tinyh264/` |
| SDL3 | 3.5.0 | SDL zlib-style license | [libsdl-org/SDL](https://github.com/libsdl-org/SDL) | `3rd-XNT/sdl3/` |

TinyH264's native decoder is based on Android's h264bsd implementation. Its
upstream README limits decoding to H.264 Baseline/Constrained Baseline and I/P
frames; it does not support B-frames. The matching Apache-2.0 license is stored
in `tinyh264/LICENSE`.


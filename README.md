# VOX

End-to-end encrypted voice chat, text chat and screen sharing for a private, invite-only server.

Get the zip from the [latest release](https://github.com/PTAV-CH/vox/releases/latest), unzip it, and start `voice.exe` in its folder `vox`. The release notes give the zip's SHA256; to check your download:

```
certutil -hashfile vox-X.Y.Z.zip SHA256
```

## License

VOX's own code is released into the public domain under the [Unlicense](https://unlicense.org): see [LICENSE.md](LICENSE.md).

VOX is built with third-party open-source components, and each keeps its own license. They are all listed, with every license in full, in [3RDPARTY.md](3RDPARTY.md).

VOX contains FFmpeg, under the LGPL 2.1. For three years after each release, anyone may ask here for the source of FFmpeg as built into it and for VOX's compiled parts, to link VOX against an FFmpeg of their own.

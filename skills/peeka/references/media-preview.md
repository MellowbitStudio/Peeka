# Media previews

Peeka 0.2.1 offers two ways to preview local video in Finder. Both depend on compatible codecs and the provider macOS selects.

| What you want to play | Requirement | Where to enable it |
| --- | --- | --- |
| Compatible MKV, WebM, AVI, MPEG-TS, AVCHD / M2TS, FLV, ASF / WMV, OGV, MPEG-PS, M2V or 3GP | Peeka Pro on macOS 14+ with the video preview engine available | Peeka → Media → Video, using the row for the container. Enable Peeka's Quick Look extension. |
| A compatible MP4 with HEVC tagged `hev1` | Free supplemental decoding on macOS 15+ | System Settings → General → Login Items & Extensions → Media Extensions → Video Decoders → **Peeka HEVC (hev1)**. The MP4 row in Peeka opens the system settings. |
| An MP4, MOV or M4V already supported by macOS | Built-in macOS playback | Try Finder Quick Look directly. |

## Play a local video with Pro

1. Check the installed Peeka version and that the file is downloaded locally. Check existing Pro entitlement and **Restore Purchases** if needed.
2. Enable the matching format under **Media → Video**. The format row lists example codecs. A disabled or unavailable row can indicate a build without the video engine.
3. Select the file in Finder and press **Space**. The floating Quick Look window starts playback. In Finder's column preview, playback starts paused.
4. Move the pointer over the preview to reveal controls for playback, seek, volume and mute. Seeking depends on the file. Close and reopen the preview after changing switches or entitlement.

## Diagnose media preview problems

- **Custom MP4 decoder:** Check for the `hev1` codec tag, macOS 15 or later and the Media Extension toggle. Reopen Finder Quick Look after enabling the decoder. Use a macOS-compatible MP4 as a comparison. **Peeka Pro is unnecessary for this decoder.**
- **TypeScript or transport stream:** The suffix `.ts` or `.mts` is ambiguous. If the file is TypeScript source, use the free TypeScript switch. If the content is a compatible transport stream, check the Pro **MPEG-TS** or **AVCHD / M2TS** switch.
- **A single file fails:** Compare with a known compatible local sample. Record the container, video/audio codecs when known, installed version/build, macOS version, format switch, entitlement and what Finder displayed. Match the specific failure before suggesting a purchase. Dedicated audio-file previews, subtitles, network streams and video export are outside this release's scope.

See [stable release notes](https://mellowbit.studio/peeka/release-notes/#release-0.2.1) for the Mac App Store changes and [TestFlight 0.2.0](testflight-0.2.0.md) for the beta record.

# Media previews

Peeka 0.2.3 plays compatible local audio and video in Finder. Playback depends on the file’s codecs and the provider macOS selects.

| What you want to play | Requirement | Where to enable it |
| --- | --- | --- |
| Compatible MKV, WebM, AVI, MPEG-TS, AVCHD / M2TS, FLV, ASF / WMV, OGV, MPEG-PS, M2V or 3GP | Peeka Pro on macOS 14+ with the video preview engine available | Peeka → Media → Video, using the row for the container. Enable Peeka's Quick Look extension. |
| Compatible MP3, MP1/MP2, M4A, AAC, WAV, AIFF, CAF, FLAC, Ogg, Opus or AC-3 | Free on macOS 14+ with a playback-enabled build | Peeka → Media → Audio. Enable the matching format and Peeka’s Quick Look extension. |
| Compatible WMA or raw DTS Core | Peeka Pro on macOS 14+ with a playback-enabled build | Peeka → Media → Audio → WMA or DTS. |
| Compatible MP4 with HEVC (hev1), H.264 (avc3) or 8-bit 4:2:0 FFV1 | Free supplemental decoding on macOS 15+ | System Settings → General → Login Items & Extensions → Media Extensions → Video Decoders → **Peeka Video Decoder**. Peeka’s MP4 row opens the system settings. |
| An MP4, MOV or M4V already supported by macOS | Built-in macOS playback | Try Finder Quick Look directly. |

## Play a local audio or video file

1. Check the installed Peeka version and that the file is downloaded locally. For a Pro format, check entitlement and **Restore Purchases** if needed.
2. Enable the matching format under **Media → Audio** or **Media → Video**. The format row lists example codecs. A disabled or unavailable row can indicate a build without the playback engine.
3. Select the file in Finder and press **Space**. The floating Quick Look window starts playback. In Finder's column preview, playback starts paused.
4. Use the playback, seek, volume and mute controls. For video, move the pointer over the preview to reveal them. Seeking depends on the file. Close and reopen the preview after changing switches or entitlement.

## Diagnose media preview problems

- **Custom MP4 decoder:** Check the codec and tag, macOS 15 or later and the Media Extension toggle. In Peeka 0.2.1, the extension is named **Peeka HEVC (hev1)** and covers compatible HEVC tagged `hev1`. Reopen Finder Quick Look after enabling the decoder. Use a macOS-compatible MP4 as a comparison. **Peeka Pro is unnecessary for this decoder.**
- **TypeScript or transport stream:** The suffix `.ts` or `.mts` is ambiguous. If the file is TypeScript source, use the free TypeScript switch. If the content is a compatible transport stream, check the Pro **MPEG-TS** or **AVCHD / M2TS** switch.
- **DTS audio or Device Tree Source:** A `.dts` suffix can mean raw DTS Core audio (Pro) or Device Tree Source (free). Check the file contents before advising which switch to use. `.dtsi` is a Device Tree Source suffix.
- **A single file fails:** Compare with a known compatible local sample. Record the container, video/audio codecs when known, installed version/build, macOS version, format switch, entitlement and what Finder displayed. Match the specific failure before suggesting a purchase. Subtitles, network streams and media export are outside this release's scope.

See [stable release notes](https://mellowbit.studio/peeka/release-notes/#release-0.2.3) for the Mac App Store changes and [TestFlight 0.2.2](testflight-0.2.2.md) for the beta record.

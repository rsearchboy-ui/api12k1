# V10.6.4 — Codec compatibility preference

- Vercel downloads now prefer progressive MP4 sources with H.264 (avc1) video and AAC (mp4a) audio, then fall back to other available progressive formats.
- Local Windows downloads now prefer H.264 + AAC, merge to an MP4 container with the installed FFmpeg, and retain fallbacks when the source does not offer those codecs.
- Added response headers identifying the container and codec-selection policy.
- This is codec-aware source selection, not a promise to transcode every source. If a source only provides AV1/VP9/HEVC or another unsupported codec, the fallback may still require a compatible player or a local transcode.
- Browserbase, TikTok link collection, and the bundled libatomic fix are preserved.

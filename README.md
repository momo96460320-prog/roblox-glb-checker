# Roblox GLB Checker

A Japanese-language, single-file preflight tool for GLB 2.0 assets headed to Roblox Studio. Open `index.html` in Chrome or Edge. Select or drag in a GLB, or click **サンプルで試す** to try the built-in synthetic sample. **結果をTXTで保存** saves a plain-text report.

- Checks triangle counts per glTF primitive, the image dimensions reported by embedded PNG/JPEG/WebP/KTX2 headers, skin joint counts, and named embedded animation clips.
- Flags meshes above 20,000 triangles, texture dimensions above 4096 px, and files above the separate 20 MB Open Cloud upload limit. These are preflight signals, not proof of successful Studio import, animation playback, avatar compliance, or moderation approval.
- Everything runs offline in the browser. There are no dependencies, analytics, external scripts, or file uploads. External texture files are not fetched, and the original model is never modified.

## 使い方

`index.html` を保存してChromeまたはEdgeで開き、GLBを選択またはドラッグしてください。「サンプルで試す」なら自分のGLBは不要です。画像やモデルは端末の外に送信されません。

## Reference

[Roblox mesh budget](https://create.roblox.com/docs/onboarding/artists#meshes) · [Texture specifications](https://create.roblox.com/docs/art/modeling/texture-specifications) · [Open Cloud upload limits](https://create.roblox.com/docs/cloud/guides/usage-assets#supported-asset-types-and-limits)

Unofficial community tool; not affiliated with Roblox. This repository includes no private character or game assets. MIT licensed.

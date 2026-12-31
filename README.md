# UnityWebGLRecorder

**English** · [简体中文](README.zh-CN.md)

A minimal, dependency-free screen recorder for **Unity WebGL** builds. It uses the browser's native `getDisplayMedia` + `MediaRecorder` APIs to capture the current tab (video + tab audio) and downloads the result as a `.webm` file when recording stops.

No Unity Recorder package, no native plugin DLL, no third-party JS library.

## Release contents

This repository ships a **`.unitypackage`**, not a full Unity project:

| File | Purpose |
| --- | --- |
| `WebGLRecorder.unitypackage` | Importable asset package — the actual deliverable |
| `README.md` / `README.zh-CN.md` | English / 简体中文 documentation |
| `LICENSE` | MIT |

A `.unitypackage` only contains assets under `Assets/` together with their `.meta` files. `ProjectSettings/`, `Packages/manifest.json`, `Library/`, URP quality profiles, and the README / LICENSE files are **not** included — which is exactly why this package is small and drops into any project.

## Requirements

| | |
| --- | --- |
| Unity | Exported and tested on 2022.3.62f3. The core has no render-pipeline dependency. |
| Platform | WebGL only |
| Browser | Chrome / Edge (Chromium) recommended; secure context required — **HTTPS or `localhost`** |
| Sample scene only | `com.unity.ugui` (legacy uGUI `Button`, `Text`, `Image`, `EventSystem`) |

## Installation

1. In your Unity project: **Assets > Import Package > Custom Package...** and select `WebGLRecorder.unitypackage`.
2. Keep all entries checked in the import dialog, then click **Import**. In particular do not uncheck `Plugins/WebGL/RecorderJSLib.jslib` and `RecorderJSPre.jspre`.
3. You now have `Assets/WebGLRecorder/` in the project.

> The `.meta` files are embedded in the `.unitypackage`, so the **WebGL-only** platform settings of the `.jslib` / `.jspre` plugins are restored automatically. No manual Plugin Inspector setup is needed; leave the `Plugins/WebGL/` path unchanged.
> GUIDs are preserved on import, so the sample scene's references (including uGUI built-in scripts) resolve correctly as long as `com.unity.ugui` is installed.

### Quick start

1. Switch to **WebGL** in `File > Build Settings`.
2. Add `Assets/WebGLRecorder/Samples/Scenes/Sample.unity` to **Scenes In Build** and make it the first scene. Importing the package does not add scenes to Build Settings automatically — without this step a build shows no recording buttons.
3. **Build And Run**, open the local URL in Chrome / Edge.
4. Click **StartRecord** → in the browser picker choose **This Tab** and enable **Share tab audio** → click **StopRecord**. The browser downloads the recording.

The sample scene loops `background.mp3` so you can verify that audio was captured.

## How it works

```
UI Button (Samples/Scripts/Recorder.cs)
  └─ WebGLRecorder.StartRecorder() / StopRecorder()      [DllImport("__Internal")]
       └─ RecorderJSLib.jslib                            (LibraryManager.library bridge)
            └─ RecorderJSPre.jspre                       (injected before the Unity loader)
                 ├─ navigator.mediaDevices.getDisplayMedia({ video, audio, preferCurrentTab })
                 ├─ new MediaRecorder(stream, { mimeType: 'video/webm; codecs=vp9,opus' })
                 └─ Blob → URL.createObjectURL → <a download> → recording.webm
```

## API

```csharp
WebGLRecorder.StartRecorder();      // start recording (async on the JS side, no callback)
WebGLRecorder.StopRecorder();       // stop and download the .webm file
WebGLRecorder.SwitchFullscreen();   // toggle browser fullscreen (not wired to a sample button)
```

Bind them to your own UI, as in `Samples/Scripts/Recorder.cs`:

```csharp
[SerializeField] private Button m_StartBtn;
[SerializeField] private Button m_StopBtn;

private void Start()
{
    m_StartBtn.onClick.AddListener(WebGLRecorder.StartRecorder);
    m_StopBtn.onClick.AddListener(WebGLRecorder.StopRecorder);
}
```

Wrap calls in `#if UNITY_WEBGL && !UNITY_EDITOR` if the same code also runs in the Editor: `WebGLRecorder.cs` is a bare `DllImport("__Internal")` and throws `EntryPointNotFoundException` outside a WebGL build.

## What's inside the package

```
Assets/WebGLRecorder/
├── WebGLRecorder.cs
├── Plugins/WebGL/
│   ├── RecorderJSLib.jslib
│   └── RecorderJSPre.jspre
└── Samples/
    ├── Scenes/Sample.unity
    ├── Scripts/Recorder.cs
    └── background.mp3          # ~2.3 MB test audio, safe to exclude
```

`Samples/` is optional — the recorder itself is only the three files above. Both `.jslib` and `.jspre` (and their `.meta`) are required.

## Exporting the package (maintainers)

This repository is release-only; the Unity source project is not stored here. To rebuild the package there, select `Assets/WebGLRecorder` in the Project window, then **Assets > Export Package...**. Verify the export list contains `RecorderJSLib.jslib`, `RecorderJSPre.jspre` and their `.meta` files, uncheck anything unrelated, and click **Export** to produce `WebGLRecorder.unitypackage`.

Or script it from an Editor script:

```csharp
using UnityEditor;

public static class ExportRecorder
{
    [MenuItem("Tools/Export WebGL Recorder")]
    public static void Export()
    {
        AssetDatabase.ExportPackage(
            "Assets/WebGLRecorder",
            "WebGLRecorder.unitypackage",
            ExportPackageOptions.Recurse);
    }
}
```

Attach the `.unitypackage` to a GitHub **Release** (or commit it to the repository root) alongside this README.

## Browser compatibility & limitations

- `getDisplayMedia` requires a **user gesture** (a click) and an explicit permission picker every time. Recording cannot start silently or be automated.
- `preferCurrentTab: true` is a Chromium-specific hint to surface the "This Tab" option; other browsers ignore it. Firefox / Safari have limited support for tab capture and tab-audio sharing.
- `audio: true` does not guarantee an audio track — the user must tick **Share tab audio** in the picker.
- `mimeType` is hard-coded to `video/webm; codecs=vp9,opus` with no `MediaRecorder.isTypeSupported` check or fallback; unsupported browsers will throw.
- The C# side has no state, callback or error reporting. If the user cancels the picker or recording fails, only the browser console shows it (`✅ 开始录屏`, `✅ 录制完成并下载`). No pause, duration limit, bitrate or resolution controls.
- Output filename is currently `录屏_原生.webm`. Edit `RecorderJSPre.jspre` (`onstop` handler) to rename it, or to POST the Blob to a server instead of downloading — a commented-out `http://localhost:5000/upload` example is already there.
- In `stopRecorder()`, `onstop` is assigned after `mediaRecorder.stop()`; it works because the event is dispatched asynchronously, but swapping the order is safer. `URL.revokeObjectURL` is also called immediately after `a.click()`.
- Exported from Unity 2022.3.62f3. Importing the sample scene into a much older Unity version may not preserve the scene serialization; the three core files are plain text and version-agnostic.

## License

Licensed under the [MIT License](LICENSE).

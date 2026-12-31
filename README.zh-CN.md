# Unity WebGL 录屏

**简体中文** · [English](README.md)

一个极简、零第三方依赖的 **Unity WebGL 录屏**方案。通过浏览器原生的 `getDisplayMedia` + `MediaRecorder` 录制当前标签页的画面与标签页音频，停止录制时自动下载 `.webm` 文件。

不需要 Unity Recorder 包、不需要原生插件 DLL、不引入任何第三方 JS 库。

## 发布内容

本仓库发布的是 **`.unitypackage` 资源包**，不是完整的 Unity 工程：

| 文件 | 说明 |
| --- | --- |
| `WebGLRecorder.unitypackage` | 可直接导入的资源包，真正的交付物 |
| `README.md` / `README.zh-CN.md` | 英文 / 中文说明 |
| `LICENSE` | MIT 许可证 |

`.unitypackage` 只会打包 `Assets/` 下的资源及其 `.meta` 文件。`ProjectSettings/`、`Packages/manifest.json`、`Library/`、URP 画质配置以及 README / LICENSE 本身都**不会**进包 —— 这也是包体很小、能直接放进任意工程的原因。

## 环境要求

| 项 | 说明 |
| --- | --- |
| Unity | 在 2022.3.62f3 上导出并测试；核心代码不依赖任何渲染管线 |
| 平台 | 仅 WebGL |
| 浏览器 | 推荐 Chrome / Edge 等 Chromium 内核浏览器；需要安全上下文，即 **HTTPS 或 `localhost`** |
| 仅示例场景需要 | `com.unity.ugui`（示例 UI 用的是传统 uGUI 的 `Button`、`Text`、`Image`、`EventSystem`） |

## 安装与使用

1. 在目标 Unity 工程中执行 **Assets > Import Package > Custom Package...**，选择 `WebGLRecorder.unitypackage`。
2. 导入对话框里保持全部勾选（尤其不要取消 `Plugins/WebGL/RecorderJSLib.jslib` 和 `RecorderJSPre.jspre`），点 **Import**。
3. 工程里会出现 `Assets/WebGLRecorder/`。

> `.meta` 已内嵌在 `.unitypackage` 中，`.jslib` / `.jspre` 的 **WebGL only** 平台设置会自动还原，无需手动到 Plugin Inspector 里配置；`Plugins/WebGL/` 路径保持不变即可。
> GUID 也会随导入保留，只要目标工程装了 `com.unity.ugui`，示例场景里的引用（含 uGUI 内置脚本）就能正常解析。

### 快速开始

1. 在 `File > Build Settings` 中切换到 **WebGL** 平台。
2. 把 `Assets/WebGLRecorder/Samples/Scenes/Sample.unity` 加入 **Scenes In Build** 并置为首个场景。导入包不会自动改 Build Settings，不加的话构建出来看不到录制按钮。
3. **Build And Run**，用 Chrome / Edge 打开本地地址。
4. 点 **StartRecord** → 在浏览器弹窗中选「此标签页」并勾选「分享标签页音频」→ 点 **StopRecord**，浏览器自动下载录屏文件。

示例场景里循环播放 `background.mp3`，用来验证音频是否被一并录入。

## 工作原理

```
UI 按钮 (Samples/Scripts/Recorder.cs)
  └─ WebGLRecorder.StartRecorder() / StopRecorder()      [DllImport("__Internal")]
       └─ RecorderJSLib.jslib                            (注册到 LibraryManager.library)
            └─ RecorderJSPre.jspre                       (在 Unity loader 之前注入)
                 ├─ navigator.mediaDevices.getDisplayMedia({ video, audio, preferCurrentTab })
                 ├─ new MediaRecorder(stream, { mimeType: 'video/webm; codecs=vp9,opus' })
                 └─ Blob → URL.createObjectURL → <a download> → 下载 webm
```

## API

```csharp
WebGLRecorder.StartRecorder();      // 开始录制（JS 侧异步，无回调）
WebGLRecorder.StopRecorder();       // 停止并下载 .webm
WebGLRecorder.SwitchFullscreen();   // 切换网页全屏（示例场景未接按钮）
```

在自己的 UI 里绑定即可，参考 `Samples/Scripts/Recorder.cs`：

```csharp
[SerializeField] private Button m_StartBtn;
[SerializeField] private Button m_StopBtn;

private void Start()
{
    m_StartBtn.onClick.AddListener(WebGLRecorder.StartRecorder);
    m_StopBtn.onClick.AddListener(WebGLRecorder.StopRecorder);
}
```

如果同一份代码也会在编辑器里跑，建议用 `#if UNITY_WEBGL && !UNITY_EDITOR` 包一层：`WebGLRecorder.cs` 是裸 `DllImport("__Internal")`，在 WebGL 构建之外调用会抛 `EntryPointNotFoundException`。

## 包内容

```
Assets/WebGLRecorder/
├── WebGLRecorder.cs
├── Plugins/WebGL/
│   ├── RecorderJSLib.jslib
│   └── RecorderJSPre.jspre
└── Samples/
    ├── Scenes/Sample.unity
    ├── Scripts/Recorder.cs
    └── background.mp3          # 约 2.3 MB 的测试音频，可不导出
```

`Samples/` 是可选的，录屏功能本身只有上面三个文件；`.jslib` 与 `.jspre`（含各自 `.meta`）缺一不可。

## 如何导出这个包（维护者）

本仓库仅用于发布，Unity 源工程不在这里。需要重新打包时，在源工程的 Project 窗口选中 `Assets/WebGLRecorder`，执行 **Assets > Export Package...**，确认导出列表包含 `RecorderJSLib.jslib`、`RecorderJSPre.jspre` 及它们的 `.meta`，取消无关项后点 **Export**，得到 `WebGLRecorder.unitypackage`。

也可以用 Editor 脚本一键导出：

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

把 `.unitypackage` 挂到 GitHub **Release**（或直接放仓库根），与 README 一起发布即可。

## 浏览器兼容性与已知限制

- `getDisplayMedia` 必须由**用户手势**（点击）触发，且每次录制都要用户手动选择共享源并授权，无法静默开始或自动化。
- `preferCurrentTab: true` 是 Chromium 特有的提示，用来让「此标签页」选项更靠前，其他浏览器会忽略；Firefox / Safari 对标签页捕获和标签页音频共享支持有限。
- `audio: true` 不保证拿到音轨，仍取决于用户是否勾选「分享标签页音频」。
- `mimeType` 硬编码为 `video/webm; codecs=vp9,opus`，没有 `MediaRecorder.isTypeSupported` 检查与回退，不支持该组合的浏览器会直接抛异常。
- C# 侧没有状态、回调或错误上报：用户取消授权、录制失败时 Unity 内无感知，只能看浏览器控制台日志（`✅ 开始录屏`、`✅ 录制完成并下载`）。也没有暂停、时长限制、码率/分辨率设置。
- 输出文件名目前是 `录屏_原生.webm`。改 `RecorderJSPre.jspre` 的 `onstop` 可自定义命名，或改为把 Blob POST 到服务器（里面已留有一段注释掉的 `http://localhost:5000/upload` 示例）。
- `stopRecorder()` 中 `onstop` 的赋值晚于 `mediaRecorder.stop()`，靠事件异步派发才生效，理论上存在竞态，调换顺序更稳妥；`URL.revokeObjectURL` 也在 `a.click()` 后立即调用了。
- 包由 Unity 2022.3.62f3 导出。导入到低很多版本的 Unity 时，示例场景的序列化可能无法完整保留；三个核心文件都是纯文本，不受版本影响。

## License

采用 [MIT 许可证](LICENSE)。

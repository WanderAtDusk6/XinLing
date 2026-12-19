# XinLingPro · Live2D 角色说明

**已安装到本机 VTube Studio。** 双击 [启动 VTube Studio](启动%20VTube%20Studio.url)，在模型列表中选择黑白猫耳头像的 **XinLingPro**。列表中的 **XinLing** 是保留的旧版。日常使用只需打开 VTube Studio，无需运行 Python、ComfyUI 或 THA4。

![XinLingPro 转头、眨眼和口型预览](release/motion.gif)

*这段动图由 Cubism Core 按预设动作渲染。真人摄像头、麦克风和 OBS 尚未实测。*

## 第一次使用

1. **选角色**　双击背景显示工具栏，点左侧人形图标，选择 **XinLingPro**。如果列表中没有新版，完全退出 VTube Studio 后重开，并清空搜索框。
2. **开面捕**　点齿轮，进入摄像头设置，选择自己的摄像头和 **Google MediaPipe**。打开追踪，正视屏幕、睁眼、自然闭嘴，点校准。
3. **试动作**　转头、眨眼、张嘴。要单眼眨眼，把 **Link Eye Blinking** 设为 **Never**。用滚轮缩放，拖动角色调整位置。
4. **可选语音口型**　先用摄像头测试。需要声音驱动时，再选择麦克风，开启 **Advanced Lipsync**，按提示校准 A、I、U、E、O。

## 文件怎么选

| 需求 | 打开这个文件 |
| --- | --- |
| 看动作或静态表情 | [动态预览](release/motion.gif) · [四格预览](fine3/poses.png) |
| 重装或换电脑 | [带头像的安装包](release/XinLingPro_Install.zip) |
| 修改立绘 | [41 层 PSD](pro/XinLingPro.psd) · [图层清单](pro/layers_manifest_XinLingPro.json) |
| 对照原画 | [原始 PNG](../character_sprite/XinLing.v3/XinLing.v3.skin1.raw.png) · [超分母版](master.png) · [闭嘴合成图](pro/XinLingPro_closed_mouth_composite.png) |
| 查看编译和验收结果 | [编译目录](fine3/p3/model_XinLingPro/) · [面捕仿真](fine3/review/XinLingPro/vts_sim.json) · [质检说明](release/QA.txt) |
| 查找历史版本或继续制作 | [制作资料与旧版归档](pro/制作资料与旧版.zip) |

**重装时**，将安装包中的整个 `xinling_pro_vts` 文件夹解压到下方的 `Live2DModels` 目录。确认 `XinLingPro.model3.json` 就在 `xinling_pro_vts` 里面，避免多套一层文件夹。已有同名角色时，先备份原目录，以保留面捕设置。只安装带头像的包即可，`release/XinLingPro_VTS.zip` 是编译器导出的原包。

## 本机位置

- **VTube Studio 模型目录**　`D:\Software\app_store\Steam\steamapps\common\VTube Studio\VTube Studio_Data\StreamingAssets\Live2DModels`
- **新版与旧版**　新版在 `xinling_pro_vts`，旧版在 `xinling_vts`。
- **成品备份**　`E:\models\XinLing\XinLingPro`
- **THA4 权重**　`E:\models\XinLing\tha4\data\tha4`
- **制作工具**　`E:\media_data\Media_Library\EasyVtuberLive2D`

## 制作与验证记录

2026 年 12 月 18 日制作。原图为 991 × 1587 的透明 PNG，经 Real-ESRGAN 超分后放入 3328 × 4992 画布。使用本机 CUDA 和 THA4 完成动作采样，导出原生 MOC3。保留了分层 PSD，未生成 Cubism Editor 的 `.cmo3` 工程。

| 项目 | 结果 |
| --- | --- |
| 模型结构 | 39 个网格、45 个变形器、62 个参数 |
| 物理效果 | 14 组，包含刘海、侧发、猫耳、领结、衣料和裙摆 |
| 面部动作 | 独立眨眼、笑眼、视线、眉毛、嘴型与五元音 |
| 已通过 | 分层与边缘检查、Core 文件一致性、物理校验、60 FPS 面捕映射仿真 |

**已知差异**　极限转头时，发尾和下颌轮廓与 THA4 参考略有不同。平均 PSNR 为 26.34 dB，低于项目建议的 26.5 dB，轮廓 IoU 为 0.968。对比 [九组姿态](fine3/review/XinLingPro/tha4_vs_core_9pose.png) 后保留当前版本，已记录 [放行原因](release/XinLingPro_gate_bypass.json)。

**继续制作**　归档保留了最终拆层脚本、工具副本、参数配置、`fine3/p2` 的绑定数据和旧版交付物。建议在项目副本中按原路径解压。修改 PSD 后需重新校验和编译，VTube Studio 不会直接读取 PSD 的修改。

**商用提示**　EasyVtuberLive2D 的环境说明将 THA4 权重标为非商用。用于商业直播前，请核实权重和角色素材的授权范围。

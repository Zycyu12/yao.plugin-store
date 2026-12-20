# 大肥鱼桌宠（official.pet）

> 爻第一个完整接入 `system.overlay` 的官方示例插件：验证「App 宿主托管系统悬浮窗 + 插件 TS 桥接调用」的权限模型，并完整复刻 DSH 大肥鱼悬浮窗（DafeiyuOverlay）的交互与动画表现。

## 功能

- 完整使用社区开源角色「大肥鱼」（鲸鱼娘）的 **120 组 412×344 透明逐帧动画，共 27,648 帧**，按宿主 `frames` 图层逐帧播放。
- 自动跟随 AI 活动状态切换动画与状态卡片：正在干活、思考中、等你确认、完成、出错、已停止、待命中（只消费最小化状态，不读取任何对话正文）。
- **四档自适应尺寸**（迷你 / 小 / 标准 / 大）：按屏幕自适应，大档接近铺满屏幕，不人为限制小尺寸；支持 20%–100% 不透明度。
- **状态卡片气泡**：复刻圆角卡片 + 淡阴影 + 状态图标 + 尾部指向 + 多行换行 + 状态配色与文案库；不可触摸，不挡操作；随角色窗口在宿主侧逐帧跟随。
- **点击互动**：上部摸摸头（`head_pat`）、左侧身体随机开心/害羞/傲娇点击动作、右侧尾巴（`tail`），带气泡回应与 1200ms 冷却。
- **长按菜单**（480ms）：标题「大肥鱼」，可调大小（迷你/小/标准/大）、气泡大小（小/标准/大）、隐藏、关闭；由桌宠窗口 + 全屏半透明遮罩两个宿主窗口模拟原生菜单。
- **拖动与甩出**：宿主原生窗口拖动 + 速度追踪、重力/弹性/摩擦/静止阈值物理甩出；拖动播放 `dragging`、松手 `dragging_release`，高速撞击触发 `impact_dizzy` 与气泡。
- **走位**：三种走位（螃蟹步 `walk`、`float_step`、`spin_run`）由宿主 `moveTo` 60fps 平滑位移，配合 `walk_start → walk_loop → walk_end` 阶段；被点击时立即停止。
- **双击选点**：双击桌宠进入全屏选点层（8 秒超时），点哪走哪；点桌宠自身取消。
- **空闲随机链与睡眠**：权重随机播 6 大类（小动作/玩耍/吃什么/时节/文字/小彩蛋）共 120 组动画，含转向镜像与文字类不镜像；3 分钟无用户活动自动入睡（`sleep_start → sleep_loop`），点击/交互/新消息后 `sleep_end` 醒来。
- **插件设置页**：显示桌宠、角色大小、显示状态气泡、气泡大小、不透明度、活泼程度、空闲散步、走动速度、跟随 AI 状态，以及演示 AI 各状态/随机动画/重置位置/检查悬浮窗权限等按钮。
- 全部悬浮窗由爻宿主统一创建、绘制、动画与保活；插件无法直接调用 `WindowManager`。
  - 每插件最多 8 个悬浮窗，全局最多 16 个，每分钟最多创建 40 次。
  - 全屏窗口每插件最多 2 个、全局最多 4 个；允许全屏不透明与可聚焦（如选点层/菜单遮罩），但 `focusable && !touchable` 的无效窗口仍会被拒绝。
  - 宿主位图缓存上限 160 MB；宿主前台服务通知栏提供「停止全部悬浮窗」按钮；关闭插件、撤销权限或退出 App 时全部窗口自动移除。

## 权限

| 权限 | 用途 |
| --- | --- |
| `system.overlay` | 通过宿主 `api.overlay` 创建桌宠、气泡、长按菜单与选点悬浮窗（需再经系统「显示在其他应用上层」授权） |
| `system.timer` | 驱动空闲随机动画、走位阶段切换、临时气泡与选点层超时 |
| `ui.settings` | 注册外观、行为、跟随状态与演示按钮等设置项 |
| `ui.toast` | 在缺少悬浮窗权限、权限就绪或收起桌宠时给出简短提示 |
| `chat.meta` | 读取 AI 活动状态（working / thinking / done / error / stopped 等），不读取消息内容 |
| `storage.kv` | 记住桌宠屏幕位置 |

插件声明模型为 UTC：启用时由宿主统一弹窗说明用途并请求授权；拒绝后可在插件设置页逐项重新授权。

## 宿主 API 使用

- `api.overlay.create / update / remove / render / preload / exists`
- `api.overlay.moveTo(id, { x, y, durationMs })`：宿主 60fps 平滑位移，结束发 `moveEnd`（`reason: "moveTo"`）。
- `api.overlay.fling(id, { vx, vy })`：宿主物理甩出，撞击发 `moveImpact`，结束发 `moveEnd`（`reason: "fling"`）。
- `api.overlay.stopMotion(id)`：停止当前位移/甩出。
- `create/update` 的 `followId / followDx / followDy`：气泡与菜单随主窗在宿主侧逐帧同步位置，避免插件 4Hz 定时器拖影。
- `pointer` 事件在原生拖动后上报实时 `windowX/windowY`，并新增 480ms 长按 `action: "longPress"`。
- `frames` 图层在非循环动画播完时发 `animationEnd`，插件据此自动回退到状态循环或推进走位阶段。

## 素材与开源声明

- 角色「大肥鱼」（鲸鱼娘）的逐帧动画素材来自开源项目 **DSH Pet**（`PC2005-cloud/dsh-pet`），经社区移植项目 **DSH 大肥鱼悬浮窗 / dsh-dafeiyu**（`QCYTSN/dsh-dafeiyu`）整理为 412×344 透明 WebP 帧序列；本插件使用其全部 120 组片段（27,648 帧），保持 412×344 原分辨率与 24fps 节奏（帧间隔 42ms），重命名为 `assets/pet_<clip>_<NNN>.webp`。
- 形象授权：**CC BY-NC-SA 4.0**（署名—非商业性使用—相同方式共享 4.0 国际）。角色原型「溟月」出自 B 站 @上善无形，DeepSeek 版女仆鲸鱼娘设计出自 B 站 @ZipZipPipe；项目与 DeepSeek 官方无关。
- 项目代码许可：DSH Pet 与 dsh-dafeiyu 的代码均为 MIT License；完整署名、来源 commit、修改说明与许可文本见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
- 因角色素材为 CC BY-NC-SA 4.0，**角色形象与动画素材（及其随附部分）不得用于商业用途**；插件部分原创代码仍适用 MIT 协议。如要商业分发，请替换为自有或已获商业授权的素材。
- 本插件不包含任何自绘角色；交互编排、状态机、气泡/菜单场景合成与设置逻辑为本插件基于爻宿主 `system.overlay` 接口独立编写，未复制参考项目的 Java 源码。
- 以上开源声明仅归属本插件，不写入 App 全局声明。若后续维护者引入任何第三方素材，请同步更新本文件与 `THIRD_PARTY_NOTICES.md`。

## 许可与随包文件

本插件采用**按内容分别授权**的方式，插件目录与安装包内均附带以下文件：

- [`LICENSE`](./LICENSE)：仅适用于本插件部分原创代码与文档（交互编排、状态机、场景合成与设置逻辑；Copyright (c) 2026 Zycyu12）的 MIT License；不适用于角色与动画素材或上游项目代码。
- [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)：上游项目来源、作者、所用提交、修改说明、角色形象出处与非官方背书声明。
- `licenses/MIT-PC2005-cloud-dsh-pet.txt`：上游 `PC2005-cloud/dsh-pet` 的 MIT 许可全文。
- `licenses/MIT-QCYTSN-dsh-dafeiyu.txt`：上游 `QCYTSN/dsh-dafeiyu` 的 MIT 许可全文。
- `licenses/CC-BY-NC-SA-4.0.txt`：角色形象与动画素材适用的 CC BY-NC-SA 4.0 完整许可文本（官方链接：<https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans>）。

再分发时请保留上述全部文件与署名；如修改角色素材或本插件素材部分，须注明修改并以 CC BY-NC-SA 4.0 相同方式共享。上述非商业限制仅针对角色形象与动画素材及其随附部分，不影响插件部分原创代码在 MIT 协议下的授权；如需将角色素材用于商业用途，必须自行获得相关权利人的书面授权，或替换掉全部 CC BY-NC-SA 4.0 素材。

## 开发说明

- `index.ts` 为带类型的源码，`index.js` 为去掉类型后的可执行入口（`manifest.json` 的 `entry` 指向 `index.js`）。修改 `index.ts` 后请同步生成 `index.js`，不要只改其中一份。
- 逐帧素材使用宿主 `frames` 图层与 `api.overlay.preload(frames)` 预加载；单帧 412×344，宿主位图 LRU 缓存上限 160 MB，正常同时驻留 2–3 组片段。
- 社区分发版可参考 `docs/plugin-sdk.d.ts` 中的 `overlay`、`AgentActivity`、`OverlayEvent` 类型声明。
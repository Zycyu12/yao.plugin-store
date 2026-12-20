# 第三方组件与开源声明（大肥鱼桌宠 official.pet）

本文件仅属于 **大肥鱼桌宠（official.pet）** 插件，不是爻整个应用的全局声明。
本插件包含下列开源项目的角色逐帧动画素材；项目代码仍遵循其各自 MIT 许可，角色形象素材遵循 CC BY-NC-SA 4.0。以下署名、来源、修改说明与许可声明随插件一并分发。

---

## 1. 主要来源：DSH Pet（dsh-pet）

- 项目名称：DSH Pet（桌面宠物）
- 作者 / 维护者：PC2005-cloud
- 项目主页：<https://github.com/PC2005-cloud/dsh-pet>
- 使用 commit：`549fff2ea33c2acfb16612c76912c6137da4a758`
- 使用内容：角色「大肥鱼 / 鲸鱼娘」的逐帧动画素材（原 `dsh-pet/assets/webm`，经上游整理、裁切为 412×344 透明 WebP 序列）
- 许可情况：
  - 项目代码：MIT License，Copyright (c) 2026 PC2005-cloud
  - 角色形象与动画素材：**CC BY-NC-SA 4.0**（署名—非商业性使用—相同方式共享 4.0 国际）
- 形象出处：宠物形象为社区二创的 DeepSeek「大肥鱼」（鲸鱼娘），**非 DeepSeek 官方形象**；原型「溟月」出自 B 站 [@上善无形](https://space.bilibili.com/4456176)，DeepSeek 版（女仆鲸鱼娘）设计出自 B 站 [@ZipZipPipe](https://space.bilibili.com/4168597)。
- 素材许可声明原文：<https://www.bilibili.com/opus/1247156596114456581>（「大肥鱼是遵守 CC BY-NC-SA 4.0 协议的形象，不可以以任何形式商业化。」）

### 本插件的使用与修改说明（CC BY-NC-SA 4.0 要求注明）

- 是否修改：是。本插件对素材进行了整理、重命名与逐帧动画适配，具体如下；未对角色造型、表情、服装或动作做重绘。
- 使用了上游全部 120 组片段（共 27,648 帧，含 `idle`/`thinking`/`working`/`success`/`error`/`sleep_*`/`walk_*`/`click_*`/`impact_dizzy` 及小动作、玩耍、吃什么、时节、文字等全部分类）。
- 从已完成接入的 `DafeiyuOverlay` 项目取得 412×344 透明 WebP 序列，**保持 412×344 原分辨率**（不再缩小），重命名为 `assets/pet_<clip>_<NNN>.webp`，未对角色造型、表情、服装或动作做重绘。
- 本插件将帧序列接入宿主声明式 `frames` 图层，并按 AI 状态、点击、拖拽/甩出、平滑走位、双击选点、空闲随机链与自动睡眠进行编排。插件 JavaScript 逻辑为按爻宿主 API 独立编写，未复制上游 Java / Kotlin 源码。
- 基于上述素材的再分发与改编须继续遵守 CC BY-NC-SA 4.0：**署名、非商业、相同方式共享**。

---

## 2. 素材整理与移植参考：DSH 大肥鱼悬浮窗（dsh-dafeiyu）

- 项目名称：DSH 大肥鱼悬浮窗 / dsh-dafeiyu
- 作者 / 维护者：QCYTSN
- 参考项目主页：<https://github.com/QCYTSN/dsh-dafeiyu>
- 使用内容：本插件使用的 412×344 透明 WebP 逐帧素材及其 24fps 节奏来自另一个 AI 已完成的 `DafeiyuOverlay` 项目资源目录；状态→片段映射、拖拽/点击/待机动作的交互语义、碰撞盒参数 `188×266 @ (124,70)`、`hit-track.txt` 逐帧偏移数据与选点虚线框样式参考了该移植项目与 `INTEGRATION.md`（其 `HitBox.java` / `HitTrack.java` / `AimView.java` / `assets/pet/hit-track.txt`）。
- 代码许可：MIT License，Copyright (c) 2026 QCYTSN
- 使用与修改说明：本插件未复制该移植项目源码，仅参考其状态映射、交互语义、碰撞盒参数与帧偏移数据，并基于爻宿主 API 独立实现；角色素材同源来自 `PC2005-cloud/dsh-pet`，适用 CC BY-NC-SA 4.0（见第 1 节）。

---

## 3. MIT License 全文

### DSH Pet（PC2005-cloud/dsh-pet）

```text
MIT License

Copyright (c) 2026 PC2005-cloud

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### DSH 大肥鱼悬浮窗（QCYTSN/dsh-dafeiyu）

```text
MIT License

Copyright (c) 2026 QCYTSN

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 4. CC BY-NC-SA 4.0 说明

- 官方许可说明（中文）：<https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans>
- 完整法律文本（中文）：<https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans>
- 随包完整英文法律文本：`licenses/CC-BY-NC-SA-4.0.txt`（来源：<https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.txt>）
- 必须满足：
  1. **署名（BY）**：注明原作者、项目名称、来源链接、许可名称，并说明是否修改（本插件已在本文件第 1 节列明）。
  2. **非商业（NC）**：不得将本角色素材或其改编用于商业用途。
  3. **相同方式共享（SA）**：基于角色素材的改编作品须以同一许可发布。
  4. **不得附加限制**：不得通过法律条款或技术措施限制他人行使该许可允许的权利。
- 本插件仅作为个人 / 非商业场景下的官方示例插件；如要进行商业发行，必须替换为该插件授权范围内的自有素材。

---

## 5. 本插件部分原创代码

- 插件部分代码为原创：声明式场景合成、状态机、拖拽/点击/空闲散步逻辑与设置项注册（`index.ts` / `index.js`），为爻官方基于宿主 `system.overlay` 接口独立编写；上游 `dsh-dafeiyu` 仅作为交互语义与碰撞参数的参考，未复制其源码。
- 上述部分原创代码与文档适用同目录 `LICENSE`（MIT License，Copyright (c) 2026 Zycyu12）。该 MIT 许可仅覆盖上述部分原创代码与文档，不覆盖任何角色形象、角色图片、动画帧或上游项目代码。
- 角色逐帧素材的版权归原作者及上游项目所有；本插件不主张对「大肥鱼 / 鲸鱼娘」角色或上游素材的所有权。
- 本插件与 DeepSeek 官方、B 站及任何角色作者、品牌方均无官方关联、赞助或背书关系；相关名称仅用于说明素材来源与满足署名要求。
- 如发现署名、来源或授权信息有误，请按仓库根目录 `DISCLAIMER.md` 的通知流程联系我们更正或下架。
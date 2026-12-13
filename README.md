<div align="center">

# 双线特工 · Dual-Line Agent

**60 秒，两条任务线，一双手。**

左手用键盘在轨道间闪避红色障碍，右手用鼠标点击绿色靶心 —— 一款单文件、零依赖的浏览器反应力小游戏。

[![License: MIT](https://img.shields.io/badge/License-MIT-7dffd0.svg)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Canvas-6fd8ff.svg)](./game/index.html)
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](./game/index.html)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-blue.svg)](https://paper168.github.io/Program_1/)

[在线试玩](https://paper168.github.io/Program_1/game/) · [项目主页](https://paper168.github.io/Program_1/) · [反馈问题](https://github.com/paper168/Program_1/issues)

</div>

---

## 简介

《双线特工》是一场关于**注意力分配**的小型测试。屏幕被中线切成两半：

- **左半场（键盘）**：蓝色方块特工在 4 条轨道上移动，红色障碍从顶部坠落，撞到就掉一条命。
- **右半场（鼠标）**：绿色靶心只存在 2.7 秒，点中加 10 分；误点红色靶子直接扣 1 条命。

两边同时在动，你必须在 60 秒里不断切换注意力，尽可能拿到更高的分数。三条命耗尽或时间结束即结算，最高分保存在浏览器本地。

整个游戏只有一个 `index.html`，没有任何第三方依赖、构建步骤或后端服务，双击就能玩。

## 在线试玩

- 游戏：<https://paper168.github.io/Program_1/game/>
- 项目介绍页：<https://paper168.github.io/Program_1/>

> 需要键盘 + 鼠标，暂不支持触屏；建议 Chrome / Edge / Firefox 全屏游玩。

## 游戏特色

| 特色 | 说明 |
| --- | --- |
| 双线并行 | 键盘闪避与鼠标点靶同时进行，真正考验分心能力 |
| 连击倍率 | 连续命中 5 个绿靶进入 ×2 得分，持续 5 秒 |
| 同步脉冲 | 空格清场，一次抹掉所有红块与红靶，冷却 10 秒 —— 救命还是破连击，自己权衡 |
| 动态难度 | 障碍下落速度随对局进度从 235 px/s 线性升到 540 px/s |
| 帧率无关 | 逻辑按 deltaTime 推进，60 Hz 与 144 Hz 屏幕手感一致 |
| 零资源加载 | 音效由 WebAudio 振荡器实时合成，无图片、无音频文件 |
| 高清自适应 | 按 `devicePixelRatio`（上限 2 倍）缩放画布，窗口变化自动重排轨道 |
| 本地存档 | 最高分写入 `localStorage`，无账号、无上传 |

## 玩法规则

1. **绿靶得分**：点中绿靶 `+10` 分，命中判定半径放宽至 1.3 倍，手抖也能中。
2. **红靶罚命**：误击红靶 `-1 ♥`，连击清零；红靶会缓慢游走。
3. **五连击倍率**：连续命中 5 个绿靶后进入 `×2` 状态，持续 5 秒。
4. **同步脉冲**：按空格释放脉冲，清空场上全部障碍与红靶，冷却 10 秒。
5. **结束条件**：生命降为 0 或 60 秒倒计时结束。结算会统计命中数、误击数、存活时间与历史最高分。

初始 3 条命；被障碍撞到后有 1 秒无敌时间，但连击会中断。

## 操作说明

| 输入 | 作用 |
| --- | --- |
| `A` / `D` | 左右切换轨道（0.14 秒换道间隔，防止连按穿模） |
| `W` / `S` | 在左半场上下移动，微调躲障位置 |
| 鼠标左键 | 点击右侧靶子：绿靶 `+10`，红靶 `-1 ♥` |
| `空格` | 同步脉冲：清空全部红块与红靶（冷却 10 秒） |
| `空格` / `回车` | 开始游戏 / 结算后立即重开 |

## 技术实现

- 原生 **Canvas 2D** + 单个 `requestAnimationFrame` 主循环，逻辑与渲染分离，按 `deltaTime` 推进。
- 全部绘制由代码完成：渐变星空、障碍、靶子、粒子爆裂、扩散光环、震屏与闪白反馈。
- **WebAudio** 振荡器实时合成 6 种音效，无外部资源，首次交互后才初始化，符合浏览器自动播放策略。
- 靶子生成时做排斥采样，最多尝试 14 次以避免重叠；布局随视口宽高实时重算。
- 单文件实现，无构建、无打包、无依赖，可直接静态托管。

## 目录结构

```text
Program_1/
├─ index.html          # 项目介绍页（GitHub Pages 首页）
├─ game/
│  └─ index.html       # 游戏本体，单文件实现
├─ LICENSE             # MIT 开源协议
├─ README.md
└─ .gitignore
```

## 本地运行

方式一：直接双击 `index.html`，或在浏览器中打开 `game/index.html`。

方式二：起一个本地静态服务器（推荐，便于调试）：

```bash
git clone https://github.com/paper168/Program_1.git
cd Program_1
python -m http.server 8000
# 浏览器访问 http://localhost:8000/game/
```

不需要安装依赖，也不需要 `npm install`。

## 部署到 GitHub Pages

本仓库是纯静态站点，根目录即发布目录：

1. 打开仓库 **Settings → Pages**；
2. **Source** 选择 `Deploy from a branch`；
3. **Branch** 选择 `main`、目录选择 `/ (root)`，点击 **Save**；
4. 稍等片刻后访问 `https://<你的用户名>.github.io/Program_1/`（游戏位于 `/game/`）。

因为入口是 `index.html`，无需额外配置构建，也无需 GitHub Actions。

## 可调参数

想改难度？游戏参数集中在 `game/index.html` 脚本开头的常量里：

| 常量 | 默认值 | 含义 |
| --- | --- | --- |
| `GAME_TIME` | `60` | 单局时长（秒） |
| `HEART_TOTAL` | `3` | 初始生命数 |
| `LANES` | `4` | 左侧轨道数量 |
| `PULSE_CD` | `10` | 同步脉冲冷却（秒） |

生成间隔、目标存活时间、连击阈值等参数在 `stateReset()` / `spawnTarget()` / `hitGreen()` 中调整。

## 贡献

欢迎提交 Issue 或 Pull Request。改动请尽量保持「单文件、零依赖」的原则，并说明修改后的玩法影响。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源，Copyright (c) 2026 paper168。

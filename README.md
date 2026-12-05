# Easy Interior 3D (ZX4)

**户型图一键生成 2D/3D 室内装修、第一人称入户漫游与无 UI 视频导出的单文件 HTML5 AI Skill**

Turn any floor plan image, hand-drawn sketch, or text description — paired with a target interior design style and per-room furniture/appliance/electrical checklist — into a zero-backend, single-file HTML5 studio featuring **2D SVG Plan Editor**, **Three.js 3D Scene**, **First-Person Guided Entry Walkthrough (入户参观)**, **Local `.glb` Hot-Swap Slots**, and **16:9 / 9:16 Zero-UI `.webm` Video Export**.

---

## Visual Preview / 效果预览

| 3D Isometric Cutaway (全局 3D 剖面) | First-Person Walkthrough (第一人称入户漫游) |
| :---: | :---: |
| ![3D Cutaway](assets/preview-cutaway.webp) | ![First-Person Walkthrough](assets/preview-walkthrough.webp) |

## 核心特性 / Features

- **一键风格与陈设生成 (One-Click Interior Styling & Furnishing)**
  - 内置 9 套主流家装风格预设（奶油风、侘寂风、意式极简、日式原木、复古法式、新中式、现代轻奢、工业风、北欧风），支持场景内一键实时切换风格对比。
  - 支持按房间解析家具、壁挂/嵌入式家电与顶面灯光暖通设备（自动识别合理离地高度 `elevM`），确保用户清单零遗漏。
- **三视图合一单文件引擎 (3-in-1 Standalone HTML5 Studio)**
  - **2D 平面**：毫米级 SVG 户型图编辑与家具/电气图层切换。
  - **3D 场景**：Three.js r160 PBR 渲染、轨道漫游、半墙剖切与材质光照联动。
  - **入户参观 (`W` 键)**：1.62m 眼高第一人称导览，自动绕墙穿门、靠近门扇自动开启、配备实时 2D 雷达小地图。
- **16:9 & 9:16 纯净无 UI 视频导出 (Zero-UI `.webm` Export)**
  - 直接在桌面端 Chrome / Edge 浏览器录制导出 1920x1080（横屏）或 1080x1920（竖屏）`.webm` 视频，录制期间自动隐藏所有悬浮面板与标注，输出纯净成片。
- **本地 `.glb` 模型热替换 & 可选 Forma CLI 扩展 (Local `.glb` & Optional Forma Add-On)**
  - 无需服务器，本地拖拽 `.glb` 构件即可按毫米真实比例替换定制柜体或家具。
  - 可选搭配 `npx -y forma-3d` 进行参数化 CSG 定制建模、3D 碰撞与净距检查 (`forma lint`)、高精度模型减面 (`decimate`) 以及工程蓝图 `.svg` / `.step` / `.3mf` 导出。

---

## 目录结构 / Repository Structure

```text
easy-interior-3d/
├── SKILL.md                          # AI Skill 主入口与工作流规范
├── README.md                         # 项目说明文档
├── LICENSE                           # 开源协议
├── .gitignore                        # Git 忽略规则
├── references/
│   ├── style-and-catalog.md          # 9 大装修风格预设与家具/家电/灯光毫米级目录
│   ├── data-schema.md                # 毫米级空间数据结构、漫游路径与人体工学规范
│   ├── engine-template.md            # 单文件 HTML5 + Three.js 三模式引擎架构与校验脚本
│   └── forma-addon.md                # 可选 Forma CLI 参数化建模与蓝图导出工作流
└── examples/
    └── kitchen-island.forma          # Forma 参数化中岛台（带水槽开孔）示例脚本
```

---

## 快速开始 / Quick Start

### 1. 作为 AI Skill 使用
将本仓库中的 `SKILL.md` 及 `references/` 目录导入支持 Skill 规范的 AI 助手（如 Gemini Skills、Claude Code / Agent Skills 等），然后向 AI 发送：

> **示例提示词：**  
> “使用 zx4，根据我上传的户型图，按【日式原木风】一键生成装修方案：  
> 客厅：直排三人沙发、75寸壁挂电视、中央空调风口、无主灯磁吸轨道灯；  
> 餐厅：1.6米长餐桌、长条吊灯、餐边柜；  
> 主卧：1.8米双人床、一门到顶衣柜、床头壁灯。”

AI 将输出一个可直接双击在 Chrome / Edge 中打开的单文件 `.html` 工作室。

### 2. 体验可选的 Forma CLI 示例（需安装 Node.js）
```bash
npx -y forma-3d eval --strict --critique --out kitchen_island.glb examples/kitchen-island.forma
```
生成 `kitchen_island.glb` 后，可在导出的 HTML 工作室右侧「GLB 构件」面板中直接拖入替换。

---

## License

This project is licensed under the terms of the [LICENSE](./LICENSE) file.

<div align="center">
  <img src="assets/icon-512.png" alt="Stability Workbench" width="96">
  <h1>稳定性研究工作台（免费版）</h1>
  <p>药物制剂小试阶段稳定性研究 · 纯本地 · 零依赖 · 浏览器打开即用</p>
</div>

[![version](https://img.shields.io/badge/version-1.0.0-blue.svg)]()
[![license](https://img.shields.io/badge/license-MIT-green.svg)]()
[![platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)]()

## 简介

面向药物制剂小试阶段的稳定性研究工具，覆盖「方案设计 → 指标/批次 → 数据回填 → 趋势可视化」的完整链路。遵循 ICH Q1 思路，内置高温、高湿、光照、加速、中间条件、长期等多套并行考察方案。

**纯本地运行**：单文件 HTML，无需联网、无需安装依赖，数据不上传。

## 功能

### 免费版可用
- **① 考察方案库**：7 套预置方案（高温 60℃/40℃、高湿、光照、加速、中间条件、长期），可新增/复制/删除，逐方案勾选时间点与考察指标
- **② 生成的考察方案**：只读展示已勾选方案
- **③ 考察批次与指标**：批号全局共享，指标按方案独立编辑
- **④ 指标数据回填**：批次 × 时间点 × 指标表，超限标红、显著变化标橙
- **⑦ 指标趋势图**：按指标逐一列出，含量较基线变化 ≥5% 自动提示

### 专业版功能（免费版保留展示但不可编辑）
- 溶出曲线全套配置、数据回填与三视图绘图
- ⑤ 多条件并列表
- ⑧ 八部分自包含 HTML 稳定性研究报告（含 AI 趋势判断）

## 安装

### 方式一：作为 WorkBuddy / CodeBuddy 技能安装（推荐）

在 WorkBuddy 或 CodeBuddy 对话中直接说：

> 帮我安装这个技能：<仓库地址>

或在技能板块点击 **添加技能 → 上传技能**，选择本仓库的 `stability-analyzer` 目录打包的 zip。

### 方式二：直接使用工具（无需 WorkBuddy）

下载 `scripts/stability_analyzer.html`，用任意现代浏览器打开即可使用。

## 使用说明

详见 [scripts/stability_analyzer_使用说明.md](scripts/stability_analyzer_使用说明.md)，包含每一步的操作说明、界面说明和数据填报规范。

## 免责声明

本工具只做设计骨架、数据记录与趋势可视化，**不编造数值、不下稳定性结论**。温湿度条件、时间点、限度须按品种、药典与 ICH Q1 生效版本核实。本报告为小试阶段数据整理，不构成稳定性结论、有效期结论或注册申报资料。

## License

MIT © 胡延贵

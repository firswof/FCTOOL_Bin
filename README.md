<div align="center">

# 🎯 PrismFilter 双色球过滤计算工作台（FCTOOL 全面升级版）

**双色球号码过滤工具 · 全空间 1,107,568 注组合秒级计算 · Lua 脚本自定义过滤 · 命中回验 · 历史数据走势分析**

[![下载（Gitee 主源）](https://img.shields.io/badge/下载-Gitee_主源-red)](https://gitee.com/firswof/prism-filter-bin/releases)
[![下载（GitHub 镜像源）](https://img.shields.io/badge/下载-GitHub_镜像源-blue)](https://github.com/firswof/PrismFilter-bin/releases)
[![版本](https://img.shields.io/badge/版本-以_Releases_最新版为准-green)](https://gitee.com/firswof/prism-filter-bin/releases/latest)
[![平台](https://img.shields.io/badge/平台-Windows_7/10/11_x64-lightgrey)](https://gitee.com/firswof/prism-filter-bin/releases)
[![形态](https://img.shields.io/badge/形态-绿色单文件·免安装-orange)](https://gitee.com/firswof/prism-filter-bin/releases/latest)

### ⭐ 本仓库已停止更新 —— [立即前往新版发布页下载最新版](https://gitee.com/firswof/prism-filter-bin/releases)

</div>

---

## 📢 重要公告：FCTOOL 已全面升级为 PrismFilter

本仓库（`FCTOOL_Bin`）是旧版双色球计算工具 **FCTOOL** 的历史归档，**已停止功能更新**。
它的全面升级版 **PrismFilter** 是一款现代化的 **Windows 桌面双色球过滤计算工作台**，
在旧版「Lua 脚本计算」的基础上重写了全部引擎与界面：

> **从 FCTOOL 到 PrismFilter 升级了什么**：命令行工具 → 图形界面工作台；
> 全空间 C(33,6)=1,107,568 注组合过滤、多线程并行、秒级完成；
> 20 项特征约束 + 6 位逐位约束 + 号码集合（命中/互斥列表）+ 命中分组容差
  + 旋转矩阵（中M保G）+ 注单打印清单；Lua 脚本编辑器（语法高亮/中文报错/骨架生成）；
> 历史开奖数据在线更新、走势图、遗漏统计、指标折线、命中回验、随机选号；
> 方案文件 AES-256-CBC 加密容器；绿色单文件免安装。

## 📥 新版下载渠道（认准官方发布源）

| 渠道 | 链接 | 说明 |
| --- | --- | --- |
| **主发布源（Gitee）** | [gitee.com/firswof/prism-filter-bin](https://gitee.com/firswof/prism-filter-bin/releases) | 最新版本下载、更新说明、按版本归档 |
| **镜像发布源（GitHub）** | [github.com/firswof/PrismFilter-bin](https://github.com/firswof/PrismFilter-bin/releases) | 同一程序、同一完整性校验（SHA-256） |
| **使用说明与产品主页** | [主源 README（产品说明页）](https://gitee.com/firswof/prism-filter-bin#readme) | 功能详情 / 免费 vs 授权 / 合规声明 / 帮助与交流 |

**免费开放**：方案编辑、历史数据、走势图、随机选号等全部配置与浏览功能；
**需要授权（仅限三项）**：全空间执行计算、Lua 脚本钩子、约束预设；命中回验依赖计算结果，随计算一同开放——**除上述三项外，其余全部功能均免费开放，无任何限制**（程序内「帮助 → 授权与购买」自助完成）。

## 🖼️ 新版界面一览（部分）

| 特征约束（20 项整体 + 6 位逐位约束） | Lua 脚本编辑器（语法高亮 · 中文报错） |
| --- | --- |
| ![PrismFilter 特征约束界面 - 双色球过滤条件设置](img/new-01-特征约束.png) | ![PrismFilter Lua 脚本编辑器 - 双色球过滤脚本](img/new-05-Lua脚本.png) |

| 运行页（全空间过滤结果实时列表） | 命中回验（注单 × 历史开奖逐期奖级统计） |
| --- | --- |
| ![PrismFilter 运行页 - 双色球组合过滤结果](img/new-06-运行页.png) | ![PrismFilter 命中回验 - 历史开奖统计](img/new-08-命中回验.png) |

| 历史数据（在线更新 · 走势分析） | （更多 15 个页面截图见新版主页） |
| --- | --- |
| ![PrismFilter 历史数据页 - 开奖数据在线更新与走势](img/new-09-历史数据.png) | ![PrismFilter 双色球过滤工作台](img/new-01-特征约束.png) |

## 🔍 功能速查（关键词索引）

- **全空间秒级计算 / 性能基准**：C(33,6) 1,107,568 组红球 × 16 蓝球 = **17,721,088 注**红+蓝全空间展开，家用电脑 8 线程实测 **1.33 秒**完整遍历（禁用所有约束的可复现基准），1772 万行结果流畅滚动浏览（虚拟化渲染）；
- **双色球过滤 / 号码过滤 / 组合过滤**：和值、跨度、奇偶比、AC 值、连号、三分区、最大同尾、尾数熵、012 路、邻差步长——20 项整体特征 + 6 位逐位独立约束，双端滑条所见即所得；
- **号码集合 / 围红 / 杀号 / 互斥条目**：命中列表与互斥列表逐条管理——
  每条 = 组号 + 号码集合 + 命中数窗口 + 启停开关 + 备注，批量导入导出 JSON、
  重复号码集合自动高亮、不可满足窗口即时标红提示；
- **旋转矩阵 / 缩注 / 中M保G / 轮转矩阵**：红球池 8~24 个、14 档保证覆盖
  （中6保6 ~ 中2保2）、固定种子可复现、冗余注自动剔除，导出 txt / 网页 / A4 打印清单；
- **注单打印清单 / A4 打印**：35 行/页分页、万注自动分批、来源署名，
  浏览器 Ctrl+P 直接打印（非投注凭证）；
- **命中分组 / 分组容差**：同组号的条目可设组级容差——不要求条条满足，
  组内达标条数落在 [下限, 上限] 即可通过；分组行可预设默认，停用条目/分组不参与；
- **蓝球独立过滤**：蓝球页独立约束——点选集合、奇偶 / 大小 / 质数 / 尾数 / 除 3 余数 /
  区间 / 上期重号 / 邻号，红蓝双链路独立或组合过滤；
- **Lua 脚本过滤**：`red_check(red, feat)` 单入口，28 个实时计算字段，支持按历史数据自动生成过滤脚本、冷热号（遗漏口径）分桶过滤；
- **命中回验 / 历史回测**：注单 × 历史开奖逐期奖级统计、单期最高、随机理论期望与倍率，导出 CSV / HTML 报告；
- **历史数据管理**：开奖历史联网一键更新（官方公开接口 · 自动检查 + 手动 · 本地缓存加速）、txt 历史文件导入、走势图、遗漏统计、21 项指标折线、统计回流反推约束范围；
- **随机选号**：数字/日期/文本/图像四种种子，同种子序列可复现，全空间均匀抽取；
- **安全与隐私**：方案文件加密容器、程序完整性自校验、核心功能本机离线、数据不出电脑；
- **合规定位**：统计、过滤与分析工具——**任何过滤都不改变单注中奖概率，无法预测开奖结果**，不构成购彩建议；请理性购彩，未成年人不得购彩。

## 🗂️ 旧版（FCTOOL）归档说明

- 旧版 FCTOOL 的说明、图示与程序包（`FCTOOL_bin.zip`）保留在本仓库下方与 `img/`、根目录中，仅供历史参考，**不再维护**；
- 旧版思路（Lua 脚本计算双色球数学信息）在 PrismFilter 中以更完整的形态实现：编辑器 + 引擎 + 对拍自测，欢迎迁移。

<details>
<summary>📜 旧版 FCTOOL 原始说明（点击展开）</summary>

### FCTOOL 说明

    1.此项目将视关注度而进行不定期更新。
    2.一般会在开奖当天上午（由于部分站点数据更新较晚）更新当期基础算法，而在开奖后对基础算法的计算结果进行统计。
    3.局限性说明，此项目旨在提供双色球计算工具（而非预测工具）以帮助用户计算任何复杂任务，其计算结果只依赖于用户算法而非此工具。
    4.计算结果输出样式可在 filter.lua 脚本中进行设置

### FCTOOL 图示

![FCTOOL.exe 旧版界面](img/i001.png)
![FCTOOL filter.lua 旧版脚本](img/i002.png)
![FCTOOL.exe 旧版界面 2](img/i003.png)

</details>

---

<div align="center">

**👉 立即前往新版下载：[Gitee 主源](https://gitee.com/firswof/prism-filter-bin/releases) ｜ [GitHub 镜像源](https://github.com/firswof/PrismFilter-bin/releases) 👈**

**理性购彩 · 量力而行 · 数据娱乐 · 拒绝预测迷信**

</div>

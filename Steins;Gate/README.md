# 《命运石之门》沉金 PCB 科技树

这里记录《命运石之门》相关沉金（ENIG）PCB 通行证工程的来源和版本演变。点击下方节点图例或名称，可以进入对应版本的 README。

## 科技树

<table>
  <tr>
    <td align="center"><a href="./01-kurisu-original/README.md"><img src="./01-kurisu-original/steins-gate-kurisu-v1.0-original-front-and-back.png" alt="红莉栖 V1.0 原始版" width="180"><br>01 · 红莉栖 V1.0</a></td>
    <td align="center">→</td>
    <td align="center"><a href="./02-kurisu-v1.2-decorative/README.md"><img src="./02-kurisu-v1.2-decorative/steins-gate-kurisu-v1.2-decorative-front-and-back.png" alt="红莉栖 V1.2 装饰精修版" width="180"><br>02 · 红莉栖 V1.2</a></td>
    <td align="center">→</td>
    <td align="center"><a href="./03-kurisu-v2.0-nfc-led/README.md"><img src="./03-kurisu-v2.0-nfc-led/steins-gate-kurisu-v2.0-nfc-led-front.png" alt="红莉栖 V2.0 NFC + LED" width="180"><br>03 · 红莉栖 V2.0 NFC + LED</a></td>
  </tr>
  <tr><td colspan="5" align="center">从红莉栖 V1.0 工程改编出的铃羽分支</td></tr>
  <tr>
    <td align="center"><a href="./04-suzuha-community-adaptation/README.md">04 · ExplosioN 铃羽社区改编版</a></td>
    <td align="center">→</td>
    <td align="center"><a href="./05-suzuha-v1.2-decorative/README.md">05 · 铃羽 V1.2 装饰精修版</a></td>
    <td align="center">→</td>
    <td align="center"><a href="./06-suzuha-v2.0-nfc-led/README.md">06 · 铃羽 V2.0 NFC + LED</a></td>
  </tr>
</table>

```mermaid
flowchart LR
    O["01 · 红莉栖 V1.0<br/>observer0703 原始版"]
    K12["02 · 红莉栖 V1.2<br/>装饰精修版"]
    K20["03 · 红莉栖 V2.0<br/>NFC + LED"]
    E["04 · 铃羽社区改编版<br/>ExplosioN"]
    S12["05 · 铃羽 V1.2<br/>装饰精修版"]
    S20["06 · 铃羽 V2.0<br/>NFC + LED"]

    O -->|装饰精修| K12
    K12 -->|加入 NFC 与 LED| K20
    O -->|角色改编| E
    E -->|装饰精修| S12
    S12 -->|加入 NFC 与 LED| S20
    K12 -.->|改良方法参考| S12
```

### 关系说明

- 实线表示工程的改编、继承或功能升级关系。
- 虚线表示铃羽版本参考了红莉栖改良版的设计整理方法。
- 每个节点的图例、简介和文件链接见对应版本 README。

## 节点资料

| 节点 | 作者 | 简介 | 工程与资料 |
|---|---|---|---|
| 01 · 红莉栖 V1.0 原始版 | observer0703 | 当前确认的最早公开沉金 PCB 通行证工程。 | [版本 README](./01-kurisu-original/README.md) · [GitHub 来源](https://github.com/observer0703/-kurisu-enig-pcb/tree/main) |
| 02 · 红莉栖 V1.2 装饰精修版 | AimeeAngelia | 红莉栖工程的装饰精修版本。 | [版本 README](./02-kurisu-v1.2-decorative/README.md) · [GitHub 项目说明](https://github.com/AimeeAngelia/-kurisu-enig-pcb/blob/main/kurisu-enig-pcb/README.md) |
| 03 · 红莉栖 V2.0 NFC + LED | AimeeAngelia | 加入无源 NFC 与暖橙 LED 背光的功能版本。 | [版本 README](./03-kurisu-v2.0-nfc-led/README.md) · [GitHub 项目说明](https://github.com/AimeeAngelia/-kurisu-enig-pcb/blob/main/kurisu-enig-pcb/README.md) |
| 04 · 铃羽社区改编版 | ExplosioN | 通过小黑盒社区分享的铃羽角色改编工程。 | [版本 README](./04-suzuha-community-adaptation/README.md) |
| 05 · 铃羽 V1.2 装饰精修版 | 本项目制作 | 从社区改编版继续整理和精修的装饰版本。 | [版本 README](./05-suzuha-v1.2-decorative/README.md) |
| 06 · 铃羽 V2.0 NFC + LED | 本项目制作 | 在铃羽 V1.2 外观基础上加入 NFC 与暖橙 LED。 | [版本 README](./06-suzuha-v2.0-nfc-led/README.md) |

## 文件范围

本目录主要保存可直接使用的 EPro2 工程和 Gerber 制造文件。版本效果图作为节点图例和设计预览一并归档，其他过程文件不放在此仓库。

## 后续节点模板

```markdown
### 编号 · 节点名称

> 图例：待补

- 作者：
- 作品：
- 简介：
- 节点关系：
- 外部来源：
- EPro2 工程：
- Gerber：
- 状态：
```

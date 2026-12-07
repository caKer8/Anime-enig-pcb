# 《命运石之门》沉金 PCB 科技树

这里记录《命运石之门》相关沉金（ENIG）PCB 通行证工程的来源和版本演变。

## 科技树

GitHub 对 Mermaid 节点点击行为的支持可能受渲染设置影响，因此每个节点同时提供可点击的图例卡片。点击节点图片或节点名称都可以进入对应版本的 README。

<table>
  <tr>
    <td align="center">
      <a href="./01-kurisu-original/README.md">
        <img src="./01-kurisu-original/steins-gate-kurisu-v1.0-original-front-and-back.png" alt="红莉栖 V1.0 原始版" width="180">
      </a><br>
      <a href="./01-kurisu-original/README.md">01 · 红莉栖 V1.0</a>
    </td>
    <td align="center">→</td>
    <td align="center">
      <a href="./02-kurisu-refined/README.md">02 · 红莉栖改良版</a>
    </td>
    <td align="center">→</td>
    <td align="center">
      <a href="./03-suzuha-community-adaptation/README.md">03 · 铃羽社区改编版</a>
    </td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td align="center">↓</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td align="center">
      <a href="./04-suzuha-v1.2-decorative/README.md">04 · 铃羽 V1.2</a>
    </td>
    <td align="center">→</td>
    <td align="center">
      <a href="./05-suzuha-v2.0-nfc-led/README.md">05 · 铃羽 V2.0 NFC + LED</a>
    </td>
  </tr>
</table>

```mermaid
flowchart LR
    O["01 · 红莉栖 V1.0<br/>observer0703 原始版"]
    A["02 · 红莉栖改良版<br/>AimeeAngelia"]
    E["03 · 铃羽社区改编版<br/>ExplosioN"]
    S1["04 · 铃羽 V1.2<br/>装饰精修版"]
    S2["05 · 铃羽 V2.0<br/>NFC + LED"]

    O -->|第一个公开来源| A
    O -->|角色改编基础| E
    E -->|工程整理与装饰精修| S1
    S1 -->|增加 NFC 与 LED| S2

    click O "./01-kurisu-original/README.md" "红莉栖 V1.0 原始版"
    click A "./02-kurisu-refined/README.md" "红莉栖改良版"
    click E "./03-suzuha-community-adaptation/README.md" "铃羽社区改编版"
    click S1 "./04-suzuha-v1.2-decorative/README.md" "铃羽 V1.2 装饰精修版"
    click S2 "./05-suzuha-v2.0-nfc-led/README.md" "铃羽 V2.0 NFC + LED"
```

### 线型说明

- 实线表示工程之间存在改编、继承或版本升级关系。
- 节点中的编号对应下方的资料卡。
- 图例位置暂时留空，后续补充各版本的 PCB 预览图或代表性图片。

## 节点资料卡

### 01 · 红莉栖 V1.0 原始版

[打开版本 README](./01-kurisu-original/README.md)

> 图例：待补

- 作者：observer0703
- 作品：牧濑红莉栖 / 《命运石之门》
- 简介：目前确认的最早公开沉金 PCB 通行证工程，也是后续改编与改良的起点。
- 节点关系：科技树的起始节点。
- 外部链接：[GitHub 仓库](https://github.com/observer0703/-kurisu-enig-pcb/tree/main)
- 工程目录：待补
- 状态：来源归档

### 02 · AimeeAngelia 红莉栖改良版

[打开版本 README](./02-kurisu-refined/README.md)

> 图例：待补

- 作者：AimeeAngelia
- 作品：牧濑红莉栖 / 《命运石之门》
- 简介：第一个对原始工程进行系统改良并公开整理的版本，包含装饰精修、制造检查和后续功能扩展。
- 节点关系：基于 01 改良，也是后续工程整理和设计升级的重要参考。
- 外部链接：[GitHub README](https://github.com/AimeeAngelia/-kurisu-enig-pcb/blob/main/kurisu-enig-pcb/README.md)
- 工程目录：待补
- 状态：外部来源

### 03 · ExplosioN 铃羽社区改编版

[打开版本 README](./03-suzuha-community-adaptation/README.md)

> 图例：待补

- 作者：ExplosioN
- 作品：阿万音铃羽 / 《命运石之门》
- 简介：基于公开红莉栖助手 PCB 工程制作的铃羽角色改编版本，通过小黑盒社区分享。
- 节点关系：从 01 延伸出的角色改编工程，是铃羽分支的原始输入。
- 外部链接：小黑盒社区帖子链接待补
- 工程文件下载：[夸克网盘](https://pan.quark.cn/s/61629044c205)，提取码：`df82`
- 工程目录：待补
- 状态：社区来源

### 04 · 铃羽 V1.2 装饰精修版

[打开版本 README](./04-suzuha-v1.2-decorative/README.md)

> 图例：待补

- 作者：本项目制作
- 作品：阿万音铃羽 / 《命运石之门》
- 简介：在 03 的基础上整理原生工程并进行装饰精修，保留沉金人物和通行证主题，形成 V1.2 版本。
- 节点关系：继承 03 的铃羽工程，并参考 02 的工程整理与检查方法。
- 工程目录：待补
- 状态：第二稿已完成，待实物打样验证

### 05 · 铃羽 V2.0 NFC + LED

[打开版本 README](./05-suzuha-v2.0-nfc-led/README.md)

> 图例：待补

- 作者：本项目制作
- 作品：阿万音铃羽 / 《命运石之门》
- 简介：在 V1.2 外观基础上加入无源 NFC 与暖橙 LED 的功能扩展版本。
- 节点关系：由 04 继续升级，增加 NFC、天线和背光电路。
- 工程目录：待补
- 状态：工程原型，待 NFC、LED 和实物制造验证

## 工程文件

> 暂时留白。后续补充各版本的工程文件、预览图、Gerber、BOM 和制造记录。

## 后续节点模板

```markdown
### 编号 · 节点名称

> 图例：待补

- 作者：
- 作品：
- 简介：
- 节点关系：
- 外部链接：
- 工程目录：
- 状态：
```

## 待补资料

- ExplosioN 小黑盒社区帖子的固定链接
- 各节点图例图片
- 各版本工程目录和文件链接

# BUG人风格迁移提示词

给一张人物参考图，再描述你想画的新角色。这个 Skill 会把参考图里的造型和绘制方法写成一份完整的中文提示词，方便你在文生图时单独使用。

**输入**　人物参考图，可附新角色设定或测试图

**输出**　一份可复制的中文提示词。这个 Skill 只处理文字，不直接生成或编辑图片。

## 试一次

在支持图片输入的 Codex 会话里附上参考图，输入以下内容。

```text
使用 $character-style-transfer-1117 分析这张参考图。
新角色是一位蓝色短发、穿橙色工装的修理师，白底、正面、全身站姿。
保留参考图的头身比例、五官构型、线条和上色方式。
发型、服装和配饰按新角色设计。只输出一份可独立使用的中文文生图提示词。
```

把返回的提示词复制到你使用的文生图工具里。想检查画风是否接近，可以先对比全身比例，再看完整面孔，最后放大观察眼睑线、发束和阴影边界。

如果生成的眼睛接近参考图，但脸型和线条差别很大，可以把原参考图、测试图和上一次的提示词一起发回来，再这样提问。

```text
使用 $character-style-transfer-1117。图一是原参考图，图二是测试图。
测试图的下巴偏尖，外轮廓线粗细过于均匀。请对照两图核实这两处差异，
保留已经合适的眼睛和配色，给我一份修订后的完整提示词。
```

## 安装到 Codex

任选一种方式。安装目录名使用 `character-style-transfer-1117`，与 [SKILL.md](SKILL.md) 中的名称一致。

### 下载 ZIP

1. 在仓库页面点击 **Code → Download ZIP**，解压压缩包。
2. 找到直接包含 `SKILL.md` 和 `agents` 的那层文件夹，将它改名为 `character-style-transfer-1117`。
3. 将整个文件夹放进用户目录下的 `.agents/skills/`。Windows 用户可以在文件资源管理器地址栏输入 `%USERPROFILE%` 进入用户目录。如果缺少对应目录，先创建它们。
4. 在 Codex 输入 `$character-style-transfer-1117` 查找技能。如果没有出现，重启 Codex 后再试。

### 使用 Git

已安装 Git 的用户可在 PowerShell、macOS 或 Linux 终端运行以下命令。

```sh
git clone https://github.com/wqd123456/character-style-transfer.git "$HOME/.agents/skills/character-style-transfer-1117"
```

通过 Git 安装后，使用以下命令更新。

```sh
git -C "$HOME/.agents/skills/character-style-transfer-1117" pull --ff-only
```

如果已经安装了同名 Skill，请先确认旧版本所在目录，避免重复安装。安装后，`SKILL.md` 应直接位于 `character-style-transfer-1117` 文件夹内。

## 写提示词时会观察什么

| 观察范围 | 具体看什么 |
| --- | --- |
| 全身 | 头脸在全身中的分量、肩宽与脸宽的关系、躯干和四肢的体量 |
| 面孔 | 脸缘转折、五官间距、眼睛开合、虹膜构造和面部留白 |
| 线条 | 外轮廓的弧直变化、线条起止、粗细变化和局部省略 |
| 色彩 | 色块面积、明度层级、皮肤色面以及明暗交界的软硬 |
| 局部 | 发束如何分组、衣褶如何转折、手脚和材质如何概括 |

更换参考图时，Skill 会从新图重新分析。参考图只拍到面部时，建议另附全身图，或直接说明你想要的头身比例和站姿。

[查看完整指令](SKILL.md) · [查看界面配置](agents/openai.yaml) · [Codex 技能使用说明](https://developers.openai.com/codex/skills/)

## 许可与署名

本仓库的原创 Skill 指令、配置与说明文档采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。你可以用于商业项目，也可以复制、改编和再分发。分享原文或改编版时，请保留作者署名、来源和许可链接。如有改动，请标明修改并保留已有的修改说明。

分享原版时，可以直接复制下面这段署名。

> 《BUG人风格迁移提示词》© 2026 BUG人（[wqd123456](https://github.com/wqd123456)）
>
> 来源：[GitHub 原仓库](https://github.com/wqd123456/character-style-transfer)
>
> 许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
>
> 修改情况：未修改。

分享改编版时，把「未修改」换成实际修改内容，例如「调整了角色比例分析步骤，新增了测试图对照示例」。

[查看完整许可条款](LICENSE)

# The Moment

作者：卧猹小李

The Moment 是一个给照片添加白色手绘情绪注释的 AI Skill。它会理解照片里的场景、人物、光线、物件和当下情绪，然后尽量保留原图风格，在照片上写下像朋友随手标注一样的中文小记。

适合把一张普通日常照，变成更适合发朋友圈、小红书、Instagram 或私聊分享的“此刻记录”。

## 它能做什么

- 给照片添加白色手绘中文注释
- 保留原图滤镜、构图、人物身份、物体位置和氛围
- 根据横屏、竖屏自动调整阅读方向
- 根据人像、美食、风景、宠物、桌面、生活小事故等场景调整注释密度
- 用一条温柔的情绪主线串起整张图
- 生成后补充一句情绪总结和三个可继续迭代的方向

## 适合谁用

- 想把生活照片做得更有表达感的人
- 想做小红书、朋友圈图文内容的人
- 想让 AI 图片输出更有“人味”的创作者
- 想保留原图，只加轻量注释层的用户

## 快速使用

在支持本地 Skill 的 Agent 或 IDE 中安装后，可以这样说：

```text
用 the moment 给这张图加白色手绘情绪注释
```

或显式触发：

```text
Use $the-moment to annotate this photo.
```

也可以直接上传照片并说：

```text
帮我把这张照片做成朋友圈那种白色手绘小记
```

## 安装方式

### Codex / OpenCode

把这个仓库克隆到你的 skills 目录：

```bash
git clone https://github.com/wocha-xiaoli/the-moment.git ~/.codex/skills/the-moment
```

或放到 OpenCode 外部 skills 目录：

```bash
git clone https://github.com/wocha-xiaoli/the-moment.git ~/.config/opencode/skills/the-moment
```

然后重启对应的 Agent 环境，让新 Skill 生效。

### 其他支持本地 Skill 的工具

把仓库目录作为本地 skill / prompt pack / capability directory 加载即可。核心入口是：

- `SKILL.md`
- `references/prompts.md`
- `agents/openai.yaml`

## 默认效果

The Moment 默认会：

1. 先观察照片里的主要内容和情绪。
2. 判断照片是人像、美食、风景、宠物、桌面还是生活场景。
3. 保留原图本身，只叠加白色手绘注释。
4. 避开脸、眼睛、主体食物、关键标志和重要纹理。
5. 让所有局部注释围绕同一个情绪方向。

## 重要原则

这个 Skill 的重点是“保留原图”。如果当前工具只能文生图，不能基于上传图片做编辑，它应该先说明限制，而不是重新画一张相似照片。

理想输出不是海报，也不是客观标签图，而是像有人认真看过这张照片，然后轻轻写下了这一刻。

## 示例提示

```text
用 the moment 处理这张图，文字少一点，留白多一点。
```

```text
用 the moment 给这张美食图加注释，感觉要温暖、馋人一点。
```

```text
用 the moment 处理这张旅行照片，想要松弛、被风吹过的感觉。
```

```text
用 the moment 给这张生活小事故照片加注释，轻轻吐槽，但要安慰一点。
```

## 文件结构

```text
the-moment/
  SKILL.md
  agents/openai.yaml
  references/prompts.md
  README.md
  LICENSE
```

## 开源协议

MIT License

## 作者

作者：卧猹小李

更多实用的请关注小红书【AI观猹员卧猹】。

小红书主页：打开小红书，搜索【AI观猹员卧猹】。

# 我来当AI（Be the AI 中文版）

一个给孩子玩的 AI 素养小游戏。孩子扮演一个最简单的 AI（二元语言模型，Bigram），数一数哪个词最常出现在后面，一个词一个词地造句；然后亲手改变 AI 的数据，最后领取证书。

## 文件说明

```
be-the-ai-zh-site/
├── public/                      ← 网站本身（Render 发布这个文件夹）
│   ├── index.html               ← 整个游戏
│   └── vendor/
│       └── html2canvas.min.js   ← 保存证书图片用的工具库（v1.4.1）
├── render.yaml                  ← Render 部署设置
├── README.md
└── .gitignore
```

这是纯静态网站，没有构建步骤，也**不依赖任何外部网站**：字体用的是设备自带的中文字体，工具库已经放在包里。

## 上传到 GitHub

1. 在 GitHub 新建一个仓库（例如 `be-the-ai-zh`），选择 **Public**。
2. 在仓库页面点 **uploading an existing file**。
3. 把解压后 `be-the-ai-zh-site` 文件夹**里面的内容**拖进去（`public` 文件夹要整个拖，保留里面的结构）。
4. 点 **Commit changes**。

上传后在 GitHub 上依次点进 `public` → `vendor`，能看到 `html2canvas.min.js` 就说明结构对了。

## 在 Render 上部署

1. 在 render.com 点 **New** → **Static Site**，选这个仓库。
2. **Build Command** 留空，**Publish Directory** 填 `public`。
3. 点 **Create Static Site**。部署完成后，在网站页面顶部能看到网址。

以后要修改，只需替换 `public/index.html` 并提交，Render 会自动重新部署。

## 游戏结构

| 关卡 | 内容 | AI 造出的句子 |
|---|---|---|
| 练习 | 4 句话，学规则 | 我喜欢小猫 |
| 第1关 | 30 句话接龙 | 我喜欢和朋友一起玩（通顺，而且句库里没有这句） |
| 第2关 | 往同一份句库里加“我喜欢吃虫子”，加到 4 句再接龙 | 我喜欢吃虫子 |
| 第3关 | 新的 30 句话 | 我用鼻子吃饭（语法对，意思好笑） |
| 第4关 | 新的 30 句话，再升级成“看 2 个词” | 我喜欢春天来了吗（语法错了）→ 我喜欢春天的花 |
| 结束 | 填空题、开放题、证书 | |

## 说明

- **进度保存**：保存在孩子自己的浏览器里，换设备或清除浏览器数据后会从头开始。
- **朗读声音**：使用设备自带的普通话声音。Edge 上优先用微软的晓晓（Xiaoxiao），Safari 上用婷婷（Tingting）。老师模式里可以手动换声音。
- **保存证书**：点击后下载为 PNG 图片，文件名是 `Be-the-AI-certificate.png`（只用英文，避免部分浏览器把中文文件名存成 “download”）。
- **在中国大陆访问**：网页本身不依赖任何国外资源，但 Render 的默认网址（onrender.com）在中国大陆经常打不开。如果主要给国内孩子用，可以直接把这个文件夹发给家长，双击 `public/index.html` 用浏览器打开就能玩；或者部署到国内能访问的平台。

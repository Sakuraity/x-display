# x-display（Chrome 扩展）

在 [X](https://x.com) 时间线、回复串与信息流中的引用推文上，按**语言白名单**显示帖子。翻译请使用 X 自带「显示翻译」，本扩展不做翻译。

**English:** MV3 Chrome extension that filters the X timeline by language whitelist (Simplified Chinese, Traditional Chinese, English). Does not translate posts — use X’s built-in translation.

## 功能 / Features

- 弹窗总开关：启用 / 关闭语言筛选
- 三种语言可多选（白名单）：**简体中文**、**繁體中文**、**English**
- 只显示正文语言符合至少一种已选语言的帖子
- 设置通过 `chrome.storage.sync` 同步

## 安装 / Install

1. `git clone https://github.com/Sakuraity/x-display.git`
2. Chrome → `chrome://extensions` → 开启 **开发者模式**
3. **加载已解压的扩展程序** → 选择克隆下来的仓库根目录（含 `manifest.json` 的文件夹）

本仓库根目录即为扩展根目录，无需构建。

## 仓库结构

```
manifest.json
lib/language.js
content/content.js
popup/
icons/
```

## 权限

- `storage`
- `https://x.com/*`、`https://twitter.com/*`

## License

MIT — see [LICENSE](LICENSE).
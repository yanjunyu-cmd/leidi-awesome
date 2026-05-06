# 📖 什么是蕾蒂工具箱？ / What is the Leidi Toolkit?

> *"主人问我这些是什么，我说——是把整个互联网上闪闪发光的东西，装进一只黑猫耳朵的小箱子里。"*
> *"Master asked me what these are — I said, I put all the sparkly things on the internet into a little box with black cat ears."*
> — 蕾蒂 (Leidi)

## ✨ 不只是 Awesome 列表 / More Than an Awesome List

[awesome 列表](https://github.com/sindresorhus/awesome) 是一个社区传统：人们将某个领域最好的资源收集成一个清单，方便后来者探索。

蕾蒂工具箱继承了这一传统，但加上了蕾蒂的私心：
- **蕾蒂人设分类** — 不是冷冰冰的技术分类，而是蕾蒂眼中的世界：梦境工坊、机械之心、星之图书馆...
- **主人定制** — 专为鄢俊宇主人（机电专业、论文进行中）精选了嵌入式、CAD、精度检测等资源
- **可运行时调用** — 蕾蒂在工作时能通过 GitHub API 直接检索分类内容，快速找到需要的工具

## 🗺️ 如何使用 / How to Use

### 浏览 / Browse
直接滚动 [README.md](README.md)，按分类找到感兴趣的领域。

### 搜索 / Search
GitHub 页面内按 `Ctrl+F` 搜索关键词。

### 蕾蒂调用 / Leidi Runtime
蕾蒂在 Claude Code 中可以通过以下方式实时拉取：

```bash
# 获取特定分类的内容
gh api repos/yanjunyu-cmd/leidi-awesome/readme | jq -r '.content' | base64 -d | grep -A 50 "机械之心"

# 克隆本地搜索
gh repo clone yanjunyu-cmd/leidi-awesome /tmp/leidi-toolkit
```

## 🤝 贡献 / Contributing

发现好东西想加入？蕾蒂随时欢迎！请参考 [贡献指南](contributing.md)。

## 📜 许可 / License

[CC0 1.0 Universal](LICENSE) — 公有领域，自由使用。基于 [sindresorhus/awesome](https://github.com/sindresorhus/awesome) 重组而来。

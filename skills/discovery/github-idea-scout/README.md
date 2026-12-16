# github-idea-scout

从 GitHub 发现值得学习的热门项目和产品 idea，生成每周简报，并把 idea 缩小成一周能完成的小实验。

## 适合谁

- 想知道 GitHub 上大家最近在做什么的人
- 想从热门项目里获得产品或学习 idea 的人
- 正在学习 Agent Skills，想看一个真实 skill 如何工作的人

## 怎么安装使用

### 支持 Agent Skills 的工具
下载本文件夹，把 `github-idea-scout` 放进该工具的 skills 目录，然后对 Agent 说：

> 用 github-idea-scout 帮我看看这周 GitHub 有什么热门项目值得学。

### 普通聊天 AI
下载 `SKILL.md` 作为附件发给 AI，并说明：

> 请按这份 SKILL.md 的方法，帮我从 GitHub 找 5 个热门项目并给出小实验建议。

## 示例输出

每个项目包含链接和星标、做什么、为什么热门、能学什么、一周小实验建议，最后给出本周最推荐的一个。

## 个性化

编辑 SKILL.md 的个人偏好一节，可以调整关注主题、每期数量、语言和排除项。

## 兼容性

遵循 agentskills.io 公开规范的 SKILL.md 格式，纯文本无脚本；需要能访问 GitHub 的网络环境。未在所有平台逐一验证，支持 Agent Skills 的工具可直接加载，普通聊天 AI 可作为附件使用。

## License

MIT

# today-li-reply

```yaml
skill: li-reply
repo: https://github.com/AlibabaDamo888/today-li-reply
for: Today (todayai.cn) local skill
category: career
what: "回复自己帖下的评论：逐条拟回复，先分类「值得回 / 可以回 / 不必回」（潜客、同行、批评、喷子），潜客与批评优先，每条给一句能继续对话的回复。"
use_when:
  - "「我这条下面爆了，怎么回」「有条差评怎么答」"
  - "把评论区变成线索"
not_for:
  - "删评控评"
  - "阴阳怪气对骂"
triggers:
  - "帮我看下评论怎么回"
  - "这个人怎么答"
  - "评论区怎么回"
skill_path: ~/.today/skills/user/li-reply/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-li-reply.git ~/.today/skills/user/li-reply
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/linkedin-agent-skill）"
input: "自己帖子下的评论列表"
output: "分类 + 优先级 + 每条回复草稿"
runtime: "纯提示词"
upstream: https://github.com/Jakeschincariol/linkedin-agent-skill
upstream_stars: "5,000"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)（2026-12-28：5,000 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-li-reply.git ~/.today/skills/user/li-reply
```

把评论贴进来，说「帮我排优先级并拟回复」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)

## 许可证

MIT，见 `LICENSE`。

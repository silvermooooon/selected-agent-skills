# Selected Agent Skills — Source Manifest

本仓库收录从 GitHub trending 中挑选的 Agent Skill，按收录时的当前版本快照存放（不跟随上游自动更新）；另含根据设计类视频整理的自制 Skill。

| Skill | 上游 / 来源 | 收录版本 / Tag | 收录时 Commit | 说明 |
| --- | --- | --- | --- | --- |
| modern-web-guidance | https://github.com/GoogleChrome/modern-web-guidance | v1.0.3 | 9eb7c2884b645e85d6da1731fcaa96f5146f01a6 | Chrome 团队出品；引导编程 Agent 使用现代浏览器标准写法 |
| ffmpeg-skill | https://github.com/kajisho5/ffmpeg-skill | v4.40.9 | 7d7c17b031631308c8a0aaefbd5b3e3211b62930 | 本地 FFmpeg 视频剪辑 Skill；探针测量 → 剪辑 → 复核 |
| stitch-skills | https://github.com/google-labs-code/stitch-skills | 无 tag（分支 main） | 7a82e1be1659aa5c1f3d99fdb5b4b34f4664e71a | Stitch MCP 配套 Skill 集合；界面设计转 React / React Native 组件 |
| capsule-button-design | 自制 Skill；来源：抖音 Mepo《为什么 99% 的 AI 都会把胶囊的设计搞错》 | — | — | 胶囊按钮图标圆心居中与圆角边距补偿规则、自检清单 |
| clean-card-shadow-design | 自制 Skill；来源：抖音 Mepo《为什么 99% 的 AI 做的卡片阴影都脏脏的？》 | — | — | 卡片多层柔影、模糊与透明度分配、环境色匹配规则、CSS 参考与自检清单 |
| gpt-6.3-astra-prompt-rules | 自制 Skill；来源：抖音截图《GPT-6.3 Astra 提示词最佳实践》，对照 OpenAI API 文档 “Using GPT-6.3” 相关主题整理 | — | — | 独立判断、自主执行、结果导向、自我验证、高效沟通、受众表达与代码动画质量规则、可复用系统提示词草稿 |
| continuous-rounded-corners | 自制 Skill；来源：抖音 Mepo《为什么 99% 的 AI 都做不好圆角？》，视频 ID 7721733975395388723 | — | — | 连续圆角曲率衔接、半径分级、跨组件一致性、iOS / Android / Web 平台实现与轮廓阴影匹配规则 |

## 收录日期
2026-12-09（UTC+8）；新增规则 Skill 于 2026-12-19、2026-12-22（UTC+8）

## 目录结构
- `skills/modern-web-guidance/`
- `skills/ffmpeg-skill/`
- `skills/stitch-skills/`
- `skills/capsule-button-design/`
- `skills/clean-card-shadow-design/`
- `skills/gpt-6.3-astra-prompt-rules/`
- `skills/continuous-rounded-corners/`

## 说明
- 各 Skill 的版权与许可证以上游仓库 `LICENSE` 为准。
- 如需升级，重新克隆上游对应 tag/commit 后替换 `skills/` 下目录，并更新本清单。

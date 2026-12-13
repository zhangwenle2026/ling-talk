# Ling Talk 🌸

玲玲专属英语口语练习 PWA（仿 Eric Talk）

- 线上: https://zhangwenle2026.github.io/ling-talk/
- 仓库: zhangwenle2026/ling-talk（GitHub Pages，main 分支）
- 结构: 3 Tab × 5 场景 × 20 句 = 300 句（已删除"每日话题"板块）
  - 🌸 日常家庭（早晨问候/家务琐事/家庭时光/兴趣爱好/晚安休息）
  - 🛍️ 出门在外（购物砍价/出行问路/餐厅点餐/看病买药/旅行出游）
  - 💼 职场英语（日常办公/会议沟通/邮件消息/项目推进/客户沟通）
- 功能: 点读TTS/听力模式/星标/掌握标记/搜索/进度localStorage
- localStorage 前缀: ling_talk_v1_（与 Eric Talk 隔离）
- 主题色: 玫瑰粉 #d63384
- sw.js: 网络优先策略，更新即时生效，离线可回退

## 发布方式
参考 assets/eric-talk/push_erictalk.py，改 repo 为 ling-talk。用 GitHub API（token 见环境变量）直接推 contents API 即可。

# 网站设计初始化 Skill

`website-design-init` 用于新网站初始化，以及现有网站的整站、多页面和共享界面重构。先理解目标站点的用户、内容、主要任务、视觉风格和技术栈，再决定每个效果适合哪个页面或组件。

- 站内切换时保留可用的公共外壳，定位当前导航，保持共同面包屑稳定，并处理回退、焦点和快速连续切页。
- 快速请求直接呈现。慢切页在导航下方使用稳定的低对比流光骨架，正文就绪时一次交接。局部更新使用原位反馈，并支持减少动效。
- 栅格和嵌套圆角按内容与表面关系组织。鼠标聚光、滚动显现、卡片悬停与淡入淡出按不同页面的任务、品牌和交互方式选择。
- 按实际业务走通列表、详情、表单或结账等路径，检查键盘、触屏、慢网和异常。
- 按数据关联性决定路由分组和请求复用。用真实浏览器检查首帧、布局位移、资源优先级、重复请求和交互延迟。

## 使用

在 Codex 中用 `$skill-installer` 安装本仓库的 [website-design-init](https://github.com/413hy/front-codex-skill/tree/main/skills/website-design-init)。安装后重新打开 Codex，再用 `$website-design-init` 发起任务。

> 用 $website-design-init 初始化这个展览网站。沿用当前技术栈，用编辑式排版建立首页、展览目录与详情，并实测导航、加载和手机布局。

> 用 $website-design-init 改造当前课程工作台的共享导航和加载体验。保留现有设计和业务流程，复查慢速切页、回退、页内筛选与减少动效。

[Skill 入口](skills/website-design-init/SKILL.md) · [跨技术栈实例](skills/website-design-init/references/implementation-examples.md) · [StormHost 整站体验案例](skills/website-design-init/references/stormhost-case-study.md)

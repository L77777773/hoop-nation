# HOOP NATION - NBA 主题前端课程项目

单文件 HTML5 网站（`index.html`），纯原生 HTML / CSS / JavaScript + jQuery，无构建工具。

## 六个页面（hash 路由）
| 路由 | 页面 | 对应评分点 |
| --- | --- | --- |
| `#/home` | 首页：Hero 轮播 + 数据条 + 今日比赛 + 数据榜 + 分区竞速 + 倒计时 | HTML5、CSS、JavaScript、Canvas、Interactions |
| `#/schedule` | 赛程比分：日期切换 + 状态筛选 | JavaScript、Interactions |
| `#/teams` | 球队目录（30 队，东西部） | CSS Grid、JavaScript |
| `#/players` | 球员数据榜（表格 sortable） | TABLE |
| `#/kyrie` | 我的最爱：凯里·欧文个人展示页（Canvas 雷达图） | CANVAS |
| `#/vote` | Fan Zone：jQuery 表单 + 校验 + localStorage + 动态表格 + Canvas 柱状图 | FORMS、JQUERY、TABLE、CANVAS |

## 技术要点
- 全站中英双语切换（`data-zh` / `data-en` + `tr(zh,en)`，默认英文）
- 深浅两套主题，CSS 变量驱动
- Canvas：首页粒子动画、技能雷达图、投票柱状图
- jQuery：Fan Zone 表单校验、动态建表、事件委托
- 响应式：1440 / 390 两档验证无横向溢出

## 说明
课程演示项目，非商业用途；比分与球员数据来自公开数据整理，与 NBA 及其关联机构无关，未获其认可或授权。

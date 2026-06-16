# portfolio-pro

完整多 section 作品集模板，适合：

- AI 产品经理 / 设计师 / 多项目候选人
- 需要展示工作经历 + 多类项目（核心 / 其他 / 个人）
- 想要专业感、配色克制的蓝白风格

预览效果可以参考 [jia-yuya.vercel.app](https://jia-yuya.vercel.app)（本模板的来源原型）。

## Section 清单

```
1. Hero（姓名 + tagline + chips + CTA + 简历下载）
2. Methodology — AI 产品设计方法论 4 大支柱
3. About — 个人能力（4-6 项能力卡）
4. Experience — 工作经历（时间轴）
5. Projects — 核心项目（每张含 metrics）
6. Other Projects — 其他项目（横排滑动，可跳子页）
7. Personal Projects — 独立开源项目（横排滑动，跳 GitHub）
8. Education — 教育经历（时间轴）
9. Contact — Footer 联系方式（电话 / 邮箱 / 简历下载）
```

## 占位符清单（必须替换）

### `{{...}}` 风格 — Claude 用 resume.json 直接替换

| 占位符 | 来源字段 | 出现位置 |
|---|---|---|
| `{{basics.name}}` | resume.json `basics.name` | title、logo (2 处)、hero h1、footer copyright |
| `{{basics.title_short}}` | `basics.title_short`（如「AI 产品经理」） | hero h1 |
| `{{basics.tagline}}` | `basics.tagline` | title meta |
| `{{basics.headline}}` | `basics.headline`（hero 主标题文案） | hero statement |
| `{{basics.summary}}` | `basics.summary`（自我介绍 60-150 字） | hero subtitle、meta description |
| `{{basics.labels[0..5]}}` | `basics.labels[]`（关键标签 chips，6 个） | hero chips |
| `{{basics.email}}` | `basics.email` | footer 邮箱链接 |
| `{{basics.phone}}` | `basics.phone` | footer 电话链接 |
| `{{basics.footerTagline}}` | 一句话定位 | footer info |
| `{{basics.footerHint}}` | 求职方向说明 | footer info |
| `{{basics.copyrightYear}}` | 年份（如 2026） | footer copyright |

### 「示范数据」section — 整段替换

模板里 **以下 section 的内容都是示范数据**（jia-yuya-- 真实简历内容脱敏后保留作 demo），**全部需要按你自己的 resume.json 重写整段**：

| Section ID | 示范数据 | 要替换为 |
|---|---|---|
| `#methodology` | 4 大支柱（业务 / AI / 系统 / 落地） | `resume.json.methodology.pillars` |
| `#about` | 6 张能力卡（行业理解 / 产品策略 / 工程协作 ...） | `resume.json.skills` |
| `#experience` | 中建八局 + 广东省建院 两段 | `resume.json.experience[]` |
| `#projects` | 智慧建筑方案 + 企业级 AI 服务运营 两张 | `resume.json.projects.core[]` |
| `#other-projects` | ArchiAI / 城市文旅 / 逍遥游 / 智社更新 4 张 | `resume.json.projects.other[]` |
| `#personal-projects` | CatCare / QuickDict / 喵仔仔 AI 日报 / 双向录音 4 张 | `resume.json.projects.personal[]` |
| `#education` | 华南农业大学硕士示范 | `resume.json.education[]` |

## 占位符规则（给 Claude）

1. **简单字段** 直接字符串替换 `{{path}}` → 实际值
2. **数组字段** 看现有示范有几条 → 按 resume.json 实际数量复制 / 删除完整 HTML 块
3. **可选字段缺失** 不要硬塞「未填写」，直接删掉对应 HTML 块（如 `basics.phone` 没填，删 footer 电话整个 `<a>` 块）
4. **示范数据全清** 不能保留任何 jia-yuya-- 的原始内容（项目名、公司名、metrics 数字、地名）

## 模板自带的交互（不要删）

- `assets/main.js` 里的横滑按钮逻辑（用 `querySelectorAll('.other-grid-frame').forEach`）
- `assets/style.css` 里的 section.alt 深浅交替 + bento-card 卡片样式 + grid-nav 圆形按钮

修改时只动 HTML 文本内容，不动 class 命名 / DOM 结构，否则 JS 和 CSS 会失效。

## 项目子页（可选）

模板**不打包** archiai.html / tourism.html 等项目子页。如果你的 `projects.core[].detailUrl` 指向子页，你需要：

1. 自己创建子页 HTML（可以复制 index.html 后大改）
2. 或者把 `detailUrl` 留空 / 删掉，让项目卡片单纯展示不跳转

## 自定义品牌色

`assets/style.css` 头部 `:root` CSS 变量：

```css
--primary: #2563eb;      /* 主色，蓝色 */
--bg-base: #f8fafc;      /* 浅色 section 背景 */
--text-main: #0f172a;    /* 主文字色 */
```

改这 3 个变量就能整体换色（暖色系 / 暗色系 / 莫兰迪色 等）。其它颜色都是基于这 3 个派生的。

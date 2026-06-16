# miao-portfolio-templates

可复用的个人作品集 / 简历主页 HTML 模板库，配套 [miao-portfolio-workflow](https://github.com/mengzheng001-prog/miao-portfolio-workflow) skill 使用。

**核心理念**：一份 resume.json 数据契约（`_schema/resume.schema.json`），多套模板共享，按风格自由切换。

## How it works

```
[Resume PDF]
    ↓ (skill Phase 1: PDF 解析)
[resume.json] —————————→ [选模板] ————→ [生成完整 portfolio/]
        ↑                    ↑
        └ 数据契约            └ 这个 repo 提供模板候选
```

## Templates

| 模板 | 风格 | 适合 | 状态 |
|---|---|---|---|
| [portfolio-pro/](./portfolio-pro) | 多 section 完整作品集（hero + 方法论 + 个人能力 + 工作经历 + 3 类项目区 + 教育 + 联系方式） · 蓝白配色 · 横滑卡片 | AI 产品经理 / 设计师 / 多项目展示 | ✅ v0.3 |
| portfolio-minimal/ | 极简单页（hero + 时间轴 + 联系方式） | 工程师 / 学生 / 不想花心思设计 | 🚧 v0.4 |

每个模板目录里都有：
- `index.html` 主页（含 `{{占位符}}`）
- `assets/style.css`、`assets/main.js`
- `_subpages/`（如有项目子页模板）
- `_README.md` 模板自带的说明（含占位符清单、定制点）

## Resume schema

`_schema/resume.schema.json` 定义了所有模板共享的数据字段：

| 字段 | 必填 | 用途 |
|---|---|---|
| `basics` | ✅ | 个人信息、tagline、links（hero + footer） |
| `experience[]` | ✅ | 工作经历，新到旧 |
| `projects.core[]` | 选 | 核心代表性项目（含 metrics） |
| `projects.other[]` | 选 | 参与的其他项目模块 |
| `projects.personal[]` | 选 | 独立开发的开源工具 |
| `education[]` | 选 | 教育经历 |
| `skills[]` | 选 | 技能分组 chips |
| `methodology` | 选 | AI 产品设计方法论 section |

完整 schema 见 [_schema/resume.schema.json](./_schema/resume.schema.json)，示例数据见 [_schema/example-resume.json](./_schema/example-resume.json)。

## 占位符约定

所有模板 HTML 用 `{{path.to.field}}` 风格占位符。常见的：

- `{{basics.name}}` → 姓名
- `{{basics.tagline}}` → tagline
- `{{#each experience}}...{{/each}}` → 循环渲染（用 Handlebars 风格，但 skill 用 Claude 即时替换，不一定要装模板引擎）

详见各模板的 `_README.md`。

## 怎么用（手动）

```bash
# 1. 克隆这个 repo
git clone https://github.com/mengzheng001-prog/miao-portfolio-templates.git

# 2. 选个模板
cp -r miao-portfolio-templates/portfolio-pro/ ./my-site/

# 3. 准备 resume.json（按 _schema/example-resume.json 改）
vim my-site/resume.json

# 4. 让 Claude 把占位符替换为真实数据
# 在 my-site/ 目录里跟 Claude 说：「把 resume.json 的内容填到 index.html 里」

# 5. 推 GitHub + Vercel 部署（参考 miao-portfolio-workflow skill）
```

## 怎么用（配合 skill 自动）

如果你用了 `miao-portfolio-workflow` skill，全流程是：

```
你给 Claude:「这是我的简历 PDF，帮我做个主页部署上线」
  ↓
Claude 自动:
  Phase 1: 解析 PDF → resume.json
  Phase 2: 从这个 repo 拉模板（默认 portfolio-pro）
  Phase 3: 填充占位符
  Phase 4: 推 GitHub + Vercel 部署
```

## 想做新模板？

欢迎 fork + PR！每个模板需要：

1. **目录命名**：`portfolio-<style>/`（如 `portfolio-creative`、`portfolio-engineer`）
2. **支持完整 schema**：哪怕某些字段不展示，也得能解析不报错
3. **占位符明确**：模板里的 `{{...}}` 必须在 `_README.md` 列清楚
4. **响应式**：mobile / tablet / desktop 都得能看
5. **零外部 CDN 依赖**（或者全部走 jsdelivr 等稳定 CDN）

## License

MIT —— 模板代码可以随便 fork、改、商用。但请保留 README 里的来源链接。

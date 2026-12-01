# 跨文化交际能力测试 (ICCT)

> Intercultural Communication Competence Test — 基于 Byram 模型的双语情境测评单页应用

单文件 HTML，零外部依赖，适配手机 / 平板 / 电脑。含双语专业讲解、15 道情境题、量化评分与三级分级、五维雷达图成绩单、个人能力分析与提升建议，以及可生成并下载的成绩证书。

## 功能特性

- **双语讲解**：测试前以逐句中英对照（双空格隔开）讲解 ICC/ICT 概念、重要性及 Byram 五维度模型。
- **15 道情境题**：五个维度各 3 题，真实跨文化场景四选一；选项已固定打乱，高分答案分散在 A/B/C/D，无规律可循。
- **量化评分 + 三级分级**：原始分换算百分制，划分为初级·起步 / 中级·进阶 / 高级·熟练。
- **五维成绩单**：SVG 雷达图 + 得分条，自动标注优势与待提升维度，逐维生成双语评语。
- **个性化建议**：针对最薄弱的两个维度给出可操作的中英双语提升建议。
- **成绩证书**：可选填写姓名，本地 Canvas 生成 1200×820 证书，一键下载 PNG。
- **体验细节**：答题进度条、本地断点续答、未答校验、平滑滚动、响应式布局、打印样式。
- **隐私安全**：所有答题、姓名、评分与证书均在浏览器本地处理，不上传任何服务器。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 主应用，完整单文件（约 206 KB）。HTML / CSS / JS / 二维码 logo 全部内嵌，**部署只需这一个文件**。 |
| `CreativeLearner-logo-公众号二维码.png` | logo 原件，透明背景，1007×610，已内嵌于 `index.html`。此文件仅作源文件备份，供以后复用，不部署也能正常运行。 |

> 说明：logo 中的二维码是 **CreativeLearner 微信公众号** 二维码（扫码关注公众号），与外语研学空间网址是两回事。外语研学空间链接为 <http://2006b.ys168.com>，在页面页脚以可点击链接形式呈现。

## 快速开始

直接双击 `index.html` 用浏览器打开即可，无需服务器、无需构建、无需联网。

如需本地服务器预览：

```bash
cd 项目目录
python3 -m http.server 8899
# 浏览器访问 http://localhost:8899
```

## 部署指南

### 第一步：上传到 GitHub

1. 登录 [GitHub](https://github.com)，点击 **New repository** 创建新仓库。
2. 仓库名建议填 `icct-test`（可自定义），选择 **Public**，勾选 **Add a README file**（可选）。
3. 点击 **Add file → Upload files**，上传 `index.html`（如需备份也可上传 logo 原件）。
4. 点击 **Commit changes** 提交。
5. 记下仓库地址，形如 `https://github.com/<你的用户名>/icct-test`。

### 第二步：用 Netlify 发布

**方式 A — 关联 GitHub（推荐，后续改动自动更新）**

1. 登录 [Netlify](https://www.netlify.com)。
2. 点击 **Add new site → Import an existing project**。
3. 选择 **GitHub**，按提示授权，找到刚才的仓库。
4. 构建设置保持默认即可：**Build command 留空**，**Publish directory 填 `/`**（纯静态站点，无需构建）。
5. 点击 **Deploy site**，等待部署完成。
6. 在 **Site settings → Change site name** 可自定义访问域名。

**方式 B — 手动拖拽（最快）**

1. 登录 Netlify，点击 **Add new site → Deploy manually**。
2. 把 `index.html` 拖进上传区域（或将文件打包为 zip 上传）。
3. 部署完成后立即获得访问网址。

> 提示：页面页脚的开源地址目前指向 `github.com/CreativeLearner`。如需改为你的实际仓库地址，用编辑器搜索 `github.com/CreativeLearner` 替换即可。

## 测评体系

### Byram 五维度

| 维度 | 英文 | 考察内容 |
| --- | --- | --- |
| 态度 | Attitudes | 对文化差异的好奇、开放与尊重，避免过早评判 |
| 知识 | Knowledge | 了解自身与他人文化、习俗规范及语境对交际的影响 |
| 解释与联系 | Interpreting & Relating | 解释文化差异、调解误解、连接不同视角 |
| 发现与互动 | Discovery & Interaction | 主动学习新文化、提问观察、实时调整行为 |
| 批判性文化意识 | Critical Cultural Awareness | 批判性评价文化习俗、反思偏见、去中心视角 |

### 评分与分级

- 每题四个选项按得体性与有效性计 **1–4 分**，15 题原始分区间为 15–60 分。
- 百分制换算：`(原始分 − 15) ÷ 45 × 100`。
- 等级划分：

| 分数 | 等级 | 英文 |
| --- | --- | --- |
| 0–59 | 初级 · 起步 | Elementary / Emerging |
| 60–79 | 中级 · 进阶 | Intermediate / Developing |
| 80–100 | 高级 · 熟练 | Advanced / Proficient |

> 本测评无"正确文化"之分，衡量的是回应的得体性与有效性，而非哪种文化更优越。结果仅供参考与学习。

## 技术实现

- 纯静态单文件，HTML / CSS / JavaScript 全部内联，**零第三方库、零网络请求**。
- 雷达图使用内联 SVG 动态绘制；成绩证书使用 Canvas API 本地生成并导出 PNG。
- logo 以 base64 内嵌，全文件仅一份数据、两处复用，保证单文件可移植。
- 答题进度通过 `localStorage` 本地保存（键名 `ict_answers_v2`），提交后自动清除。
- 响应式布局采用 CSS Grid / Flexbox，断点适配移动端；含 `@media print` 打印样式。

## 作者与链接

**By CreativeLearner**

- 外语研学空间：<http://2006b.ys168.com>
- GitHub：<https://github.com/CreativeLearner>
- 微信公众号：扫描页面中的 logo 二维码关注

---

如需修改题目、维度文案、等级标准或配色，可直接编辑 `index.html`：题目数据在 `const Q` 数组，维度定义在 `const DIMS`，等级标准在 `const LEVELS`，配色在 CSS 的 `:root` 变量中。

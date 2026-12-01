# 发疯等级评定

> 机构无证经营。等级按你的选择算，百分比是编的。

**在线体验：<https://wang-stares.github.io/mental-status-lab/>**

一个恶趣味人格测试。12 道题，测出你的**发疯等级 1–9 级**，最后给你一份可以截图发群里的「评定报告」。

<img src="cover.png" alt="发疯等级评定" width="100%">

## 玩法

- 12 道题分 4 类：**社交疯 · 情感疯 · 职场疯 · 生活疯**，每类 3 题
- 每题 4 个选项，分别计 0–3 分，满分 36 分，换算成 0–100 的「发疯值」
- 每 11 分一档，对应 **Lv.1 – Lv.9** 九个人类等级：

| 等级 | 名称 |
| --- | --- |
| Lv.1 | 正常人（存疑） |
| Lv.2 | 轻微人味 |
| Lv.3 | 疑似人类 |
| Lv.4 | 确诊为人 |
| Lv.5 | 间歇性人类 |
| Lv.6 | 稳定发疯 |
| Lv.7 | 人形天灾 |
| Lv.8 | 已无人类特征 |
| Lv.9 | 已飞升 |

- 四类里得分率最高的那一类，会被标成你的**主要病灶**
- 结果一键存成 1080×1440 的图，直接发朋友圈 / 小红书 / 群里互相伤害

## 功能

| 功能 | 说明 |
| --- | --- |
| 逐题作答 | 一屏一题，自动跳转；支持 `1–4` 键选择、`Backspace` 回上一题 |
| 评定报告 | 病历单视觉：巨号 Lv. 数字、9 格等级量表、发疯值、主要病灶、三条临床症状、高危时段、处方、身份认知、红色「已确诊」印章 |
| 保存报告图 | 纯 Canvas 手绘 1080×1440 分享图，不依赖任何截图库 |
| 复制结果文案 | 生成一段可以直接粘贴的结果文案 |
| 9 级等级表 | 弹窗查看全部九级，并标出「你在这一级」 |
| 评定依据 | 弹窗交代计分方式，免得有人真的拿它当诊断 |
| 单文件 | 无框架、无构建、无外部请求，一个 HTML 就是全部 |

## 本地跑一下

直接双击 `index.html` 就行。

想用本地服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

### 方式一：网页上传（不用装 Git）

1. 在 GitHub 新建一个仓库，比如 `mental-status-lab`，可见性设为 **Public**。
2. 进入仓库 → **Add file → Upload files**，把 `index.html`、`cover.png`、`README.md`、`LICENSE` 拖进去，提交。
3. 仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main` + `/ (root)`，点 Save。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`。

### 方式二：命令行

```bash
git init
git add .
git commit -m "feat: 发疯等级评定"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

推送完再去 **Settings → Pages** 打开一次（配置同上）。

### 用自己的域名

Settings → Pages → **Custom domain** 填域名，然后在域名商那里加一条 CNAME 记录指向 `<你的用户名>.github.io`。

> `index.html` 是根目录入口，GitHub Pages 会自动把它当首页，不需要额外配置。

## 部署到 GitLab Pages

仓库里已经放好 `.gitlab-ci.yml`，推上去就会自动发布，不用手动配置。

1. 在 GitLab 新建项目（可见性选 **Public**），把整个文件夹推上去。
2. 打开 **Build → Pipelines**，等 `pages` 任务变绿（通常 30 秒内）。
3. 到 **Deploy → Pages** 拿地址，形如 `https://<用户名>.gitlab.io/<项目名>/`。

```bash
git init
git add .
git commit -m "feat: 发疯等级评定"
git branch -M main
git remote add origin https://gitlab.com/<你的用户名>/<项目名>.git
git push -u origin main
```

> 自建 GitLab 的 Pages 地址由管理员配置的域名决定，路径规则一样。
> 如果 Pages 提示无权限，去 **Settings → General → Visibility** 确认项目是 Public。

## 想改点什么

全在一个文件里，按注释找位置：

- **改题目**：搜索 `const QUESTIONS`。每题是 `{ cat, q, opts[] }`，`opts[].v` 是这个选项的分值（0–3），`cat` 是它归属的病灶分类。
- **改等级**：搜索 `const LEVELS`。每级有 `lv`、`name`、一句毒舌评语、三条临床症状、高危时段、处方、两栏身份认知。九级的文案互不重复，改的时候注意别把分档搞乱（11 分一档）。
- **改病灶分类**：搜索 `const CATS`，键要跟题目的 `cat` 对上。
- **改配色**：搜索 `:root`。`--paper` 纸色、`--ink` 墨色、`--red` 印章红。
- **改分享图尺寸**：搜索 `CARD_W` / `CARD_H`；版面在 `drawShareCard()` 里。

## 说明

- 纯前端，不收集任何数据，不上传任何东西，刷新即清空。
- 结果只存在当前页面里，没有后端、没有埋点。
- 本测试是娱乐内容，不构成任何心理或医学诊断。里面的等级和百分比全是编的。如果你状态真的不太好，请去找一个能认真听你说话的人，或者专业人士——那比这张纸有用得多。

## License

[MIT](LICENSE)

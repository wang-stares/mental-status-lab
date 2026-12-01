# 精神状态鉴定所

> 本测试不具备任何科学依据，但句句属实。

**在线体验：<https://wang-stares.github.io/mental-status-lab/>**

一个恶趣味人格测试。12 道题，4 个维度，16 种人格，最后给你一份可以截图发出去的「诊断报告」。

<img src="cover.png" alt="精神状态鉴定所" width="100%">

## 玩法

- 4 个维度：**稳定 ↔ 发疯** · **直球 ↔ 阴阳** · **社恐 ↔ 社牛** · **卷 ↔ 摆烂**
- 每个维度 3 道题，选完换算成百分比，拼出 4 位字母编号（比如 `WYSB` 职场老狐狸）
- 16 种人格各有自己的临床表现、高能场景、处方、天选搭子和饲养难度
- 结果可以一键存成 1080×1440 的图，直接发朋友圈 / 小红书 / 群里互相伤害

## 功能

| 功能 | 说明 |
| --- | --- |
| 逐题作答 | 一屏一题，自动跳转；支持 `1–4` 键选择、`Backspace` 回上一题 |
| 结果报告 | 病历 / 诊断单视觉，维度条动画，红色「确诊」印章 |
| 保存图片 | 纯 Canvas 手绘 1080×1440 分享图，不依赖任何截图库 |
| 复制文案 | 生成一段可以直接粘贴的结果文案 |
| 16 型图鉴 | 弹窗查看全部类型，看看自己差哪一横 |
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
git commit -m "feat: 精神状态鉴定所"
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
git commit -m "feat: 精神状态鉴定所"
git branch -M main
git remote add origin https://gitlab.com/<你的用户名>/<项目名>.git
git push -u origin main
```

> 自建 GitLab 的 Pages 地址由管理员配置的域名决定，路径规则一样。
> 如果 Pages 提示无权限，去 **Settings → General → Visibility** 确认项目是 Public。

## 想改点什么

全在一个文件里，按注释找位置：

- **改题目**：搜索 `const QUESTIONS`。每题是 `{ axis, tag, q, opts[] }`，`opts[].v` 是这个选项在该维度上的分值（0–3）。
- **改人格**：搜索 `const TYPES`。键是 4 位编号，值是名字、标语、口头禅、三条临床表现、高能场景、处方、天选搭子、饲养难度。
- **改维度**：搜索 `const AXES`。注意改完之后，`TYPES` 里的键也要跟着改。
- **改配色**：搜索 `:root`。`--paper` 纸色、`--ink` 墨色、`--red` 印章红。
- **改分享图尺寸**：搜索 `CARD_W` / `CARD_H`。

## 说明

- 纯前端，不收集任何数据，不上传任何东西，刷新即清空。
- 结果只存在当前页面里，没有后端、没有埋点。
- 本测试是娱乐内容，不构成任何心理或医学诊断。如果你状态真的不太好，请去找一个能认真听你说话的人，或者专业人士——那比这张纸有用得多。

## License

[MIT](LICENSE)

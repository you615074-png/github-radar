# 📡 GitHub 雷达

> **状态：已暂停（2026-12-07）。** 每日运行已关闭，不再发邮件；网站和历史数据保留。恢复方法见下方 [暂停与恢复](#暂停与恢复)。

每天自动从 GitHub 热门项目里挑出一个最值得产品化的项目，生成日报、社交媒体文案、私人创业笔记和一个在线概念 demo，然后发到邮箱。

- 公开网站：https://you615074-png.github.io/github-radar/
- 运行时间：只用 GitHub 自带的定时任务（每小时一个触发点，实际一天跑一两次，会晚几个小时）。只在 DeepSeek 谷时开跑，同一期只生成一次，一期从 UTC 10:00（北京 18:00）算起；邮件通常在太平洋时间上午到中午之间送达（见 `radar/offpeak.py`）

## 流程

| 步骤 | 内容 | 代码 |
|---|---|---|
| 采集 | Trending 日榜和周榜 + Search API 新项目，记录 star 快照 | `radar/collect.py` |
| 过滤 | 去掉 fork、无 License、列表和教程类、已上榜的 | `radar/filters.py` |
| 打分 | DeepSeek 按传播价值和创业价值打分，7 天内复用缓存 | `radar/score.py`、`prompts/score.*` |
| 生成 | 日报、文案、创业笔记、单文件 demo | `radar/generate.py`、`prompts/content.*`、`prompts/demo.*` |
| 检查 | 静态规则 + Playwright 实测，不通过就让模型修改，最多 3 次，再不行换第 2 名 | `radar/check_demo.py` |
| 发布 | 提交 `data/`、`site/`，部署 GitHub Pages | `.github/workflows/daily.yml` |
| 邮件 | Gmail 发给自己。创业笔记和文案只在邮件里，不进仓库 | `radar/mailer.py` |

## 配置密钥（只需一次）

在终端运行下面三条命令，按提示粘贴对应的值：

```bash
gh secret set DEEPSEEK_API_KEY --repo you615074-png/github-radar
gh secret set GMAIL_ADDRESS --repo you615074-png/github-radar
gh secret set GMAIL_APP_PASSWORD --repo you615074-png/github-radar
```

手动触发一次：

```bash
gh workflow run daily-radar --repo you615074-png/github-radar
```

## 切换模型

模型通过环境变量配置，在 `daily.yml` 的 `env` 里加上即可：

- `MODEL_SCORE` / `MODEL_WRITE` / `MODEL_DEMO`：默认都是 `deepseek-flash`，可改为 `deepseek-v4-pro`
- 换成 OpenAI：设置 `LLM_BASE_URL=https://api.openai.com/v1` 和 `LLM_API_KEY`，再改模型名

## 本机准备（调试和深挖用）

```bash
uv venv -p 3.12 .venv && uv pip install -p .venv/bin/python -r requirements.txt
.venv/bin/python -m playwright install chromium
```

本地试跑（用 dsh 调 DeepSeek，不发邮件，结果在 `out/`）：

```bash
GITHUB_TOKEN=$(gh auth token) LLM_BACKEND=dsh .venv/bin/python -m radar.main --dry-run --limit 8
```

## 深挖 demo（本机，用 codex）

```bash
./deep_dive.sh https://github.com/owner/repo
```

codex 在隔离的临时目录里构建（只能写该目录，不联网），通过检查后发布到网站的「深度 demo」栏目。

## 调整评分

评分标准在 `prompts/score.system.md`，权重在 `radar/score.py` 的 `aggregate()`，漏斗大小在 `radar/config.py`。

## 暂停与恢复

### 恢复我自己的这份（you615074-png/github-radar）
密钥（`DEEPSEEK_API_KEY`、`GMAIL_ADDRESS`、`GMAIL_APP_PASSWORD`）暂停时没有删，还在仓库里，恢复只要一条命令：

```bash
gh workflow enable daily-radar -R you615074-png/github-radar
```

恢复后它会按定时任务自己跑，下一个落在 DeepSeek 谷时的触发会生成新一期并发邮件。想马上跑一次（峰时会自动跳过，不花钱）：

```bash
gh workflow run daily.yml -R you615074-png/github-radar
```

如果恢复后收到"运行失败"邮件，或者一直收不到邮件，先查这三件事：
- DeepSeek 余额是否用完，或 API key 是否失效：去 DeepSeek 后台充值或换 key，再 `gh secret set DEEPSEEK_API_KEY -R you615074-png/github-radar`
- Gmail 应用专用密码是否失效（改过 Google 密码会失效）：到 https://myaccount.google.com/apppasswords 新建一个，再 `gh secret set GMAIL_APP_PASSWORD -R you615074-png/github-radar`
- DeepSeek 是否改了峰谷时段或模型名：改 `radar/offpeak.py` 里的 `PEAK_HOURS_UTC`，或 `radar/config.py` 里的模型名

### 暂停
```bash
gh workflow disable daily-radar -R you615074-png/github-radar
```

### 别人想自己跑一份
1. Fork 这个仓库（或 Use this template）
2. 在自己的仓库里设三个密钥：`DEEPSEEK_API_KEY`、`GMAIL_ADDRESS`、`GMAIL_APP_PASSWORD`（Gmail 需要先开两步验证，再建应用专用密码）。邮件会发到 `GMAIL_ADDRESS` 自己
3. Settings → Pages → Source 选 **GitHub Actions**
4. Actions 页面启用工作流（fork 的仓库默认关闭定时任务），然后手动运行一次
5. 可选：在 Settings → Variables 里设 `X_HANDLE`，网站上会显示你的 X 账号

## 许可证

MIT，见 [LICENSE](LICENSE)。

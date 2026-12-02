# Codex 安装教程（2026 版）：macOS / Windows / Linux 三端，从装到跑通第一条命令

![更新](https://img.shields.io/badge/更新-2026年12月-success) ![平台](https://img.shields.io/badge/平台-macOS%20%7C%20Windows%20%7C%20Linux-blue) ![许可](https://img.shields.io/badge/许可-MIT-green)

> 这篇主要讲一件事：把 Codex 装到能用 —— 覆盖 macOS / Windows / Linux 三端安装（CLI、桌面 App 与 IDE 插件），每一步后面写明「怎么确认这步真的成功了」。
> 装完之后如果卡在额度或付款上，第八节给了三条解法。
> 官方文档我都附了原始链接；凡是踩坑经验，都明确标了「我」。

> 核验日期：2026-12-03 · [网页版阅读](https://cc-studi0.github.io/codex-install-guide/) · 姊妹篇：[Codex 充值 / 额度指南](https://github.com/cc-studi0/codex-daichong) · [ChatGPT 充值 / 代充指南](https://github.com/cc-studi0/chatgpt-plus-recharge-guide)

<details>
<summary><strong>📖 目录（点击展开）</strong></summary>

- [一、Codex 是什么、你要装的是哪一个](#一codex-是什么你要装的是哪一个)
- [二、Codex 安装前的 30 秒检查（省掉一半报错）](#二codex-安装前的-30-秒检查省掉一半报错)
- [三、Codex 安装方式怎么选：脚本 / npm / Homebrew / winget / 手动](#三codex-安装方式怎么选脚本--npm--homebrew--winget--手动)
- [四、macOS / Linux 上安装 Codex](#四macos--linux-上安装-codex)
- [五、Windows 安装 Codex（含桌面 App 与 IDE 插件入口）](#五windows-安装-codex含桌面-app-与-ide-插件入口)
- [六、Codex 登录：ChatGPT 账号还是 API Key](#六codex-登录chatgpt-账号还是-api-key)
- [七、Codex 怎么用：第一次跑起来的三个动作](#七codex-怎么用第一次跑起来的三个动作)
- [八、装好了但额度不够：三种解法，按成本排](#八装好了但额度不够三种解法按成本排)
- [九、codex安装失败的 12 类报错，按这个顺序排查](#九codex安装失败的-12-类报错按这个顺序排查)
- [十、Codex 更新命令与卸载](#十codex-更新命令与卸载)
- [十一、Codex 安装常见问题 FAQ](#十一codex-安装常见问题-faq)

</details>

---

## 一、Codex 是什么、你要装的是哪一个

我一开始就装错过。搜「codex安装」「codex 安装」出来的东西至少有四个不同的入口，混在一起会浪费你一晚上：

| 你看到的 | 它是什么 | 装完长什么样 |
| --- | --- | --- |
| **Codex CLI** | 终端里的命令行工具 | 输入 `codex` 进交互界面 |
| **Codex 桌面 App** | macOS / Windows 图形客户端（集成在 ChatGPT 桌面端中） | 有窗口、有侧边栏和多任务管理，也可在终端运行 `codex app` 呼出 |
| **IDE 插件** | VS Code / Cursor / Windsurf 等编辑器里的官方扩展 | 编辑器侧边栏多一个 Codex 面板 |
| **Codex Web（云端代理）** | 浏览器里的云端任务（[chatgpt.com/codex](https://chatgpt.com/codex)） | 网页，不占本地空间 |

**这篇以 Codex CLI 为主线**，因为它是四条路里最稳、报错最好查、也最不挑系统的一条。**桌面 App（macOS / Windows）与 IDE 插件的安装方式，我放在了第五节末尾的 5.5 节**。

> 一句话区分：**CLI 是底座，桌面 App 和插件是图形外壳。** 它们共享同一个 ChatGPT 账号的套餐额度，先确认主入口装通，另外两个基本就是点下一步的事。

## 二、Codex 安装前的 30 秒检查（省掉一半报错）

这三条不查，后面八成要回头补：

```bash
# 1. Node.js 在不在，版本够不够（如果走 npm 安装，官方 package.json 要求 16+，建议 20 或 22 LTS）
node -v
npm -v

# 2. 你的终端是哪个 shell（后面 PATH 问题要用）
echo $SHELL        # macOS / Linux
# Windows PowerShell: $PSVersionTable.PSVersion

# 3. npm 全局目录在不在 PATH 里（这是最高频的「装成功了但 command not found」）
npm config get prefix
```

第三条要特别看：`npm config get prefix` 输出的路径，必须能在 `echo $PATH` 里找到。找不到的话，你 `npm install -g` 会显示成功，但敲 `codex` 就是 command not found —— 权限没问题，是路径没通。

**没有 Node.js 也没关系**：走官方独立安装脚本、Homebrew 或 winget 都不依赖 Node.js。如果确实想走 npm，去 [nodejs.org](https://nodejs.org/) 下 LTS 版，Windows 上安装时记得勾 **Add to PATH**。

## 三、Codex 安装方式怎么选：脚本 / npm / Homebrew / winget / 手动

| 方式 | 适合谁 | 一条命令 | 更新方式 |
| --- | --- | --- | --- |
| 官方独立安装脚本 | **推荐，最省事，不依赖 Node.js** | 见第四节 / 第五节 | 同一条命令重跑 |
| npm | 已经装了 Node、习惯 npm 管全局包 | `npm install -g @openai/codex` | `npm install -g @openai/codex@latest` |
| Homebrew | macOS 用户，且已经在用 brew | `brew install --cask codex` | `brew upgrade --cask codex` |
| winget | Windows 用户 / 企业电脑受限网络 | `winget install -e --id OpenAI.Codex` | `winget upgrade OpenAI.Codex` |
| 手动下载二进制 | 公司网络装不了脚本、或者要指定版本 | 见 9.3 节（12 类报错里的第 3 条） | 手动替换 |

来源：[Codex CLI 官方文档](https://learn.chatgpt.com/docs/cli)、[OpenAI Codex 开源仓库](https://github.com/openai/codex)

我的选择：**优先官方脚本**。理由是它直接下载编译好的原生二进制、自己处理 PATH 和架构判断，出错时提示也比 npm 的 `EACCES` 明确。npm 和 winget 留作备选 —— 有些公司网络会拦 `releases.openai.com` 的脚本下载，但 npm 镜像或微软源能通。

## 四、macOS / Linux 上安装 Codex

### 4.1 官方独立安装脚本（推荐，最快）

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

脚本默认从 `releases.openai.com/codex` 拉取二进制；如果你的网络拉默认源超时，可以直接加环境变量强制回落到 GitHub Releases：

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

装完**关掉当前终端窗口，重开一个**。这一步很多人省掉，然后在旧窗口里敲 `codex` 报 command not found，以为装失败了 —— 其实是 PATH 还没在当前 shell 里生效。

验收：

```bash
codex --version
```

能打印版本号就成了。打印不出来就看 9.1 节。

### 4.2 npm 安装 Codex CLI

```bash
npm install -g @openai/codex
```

如果报 `EACCES` 权限错误，**不要**用 `sudo npm install -g`（会把手里的全局目录搞成 root 所有，后面每次都要 sudo）。用这两个办法之一：

```bash
# 办法一：改 npm 全局目录到用户目录（推荐）
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.zshrc   # bash 用 ~/.bashrc
source ~/.zshrc

# 办法二：用 nvm 装 node，nvm 的全局目录本来就在用户目录下
```

改完再跑一次 `npm install -g @openai/codex`。

### 4.3 Homebrew 方式（仅 macOS）

```bash
brew install --cask codex
brew upgrade --cask codex   # 以后更新用这条
```

注意是 `--cask` 不是 `brew install codex`，写成后者会装到别的东西上。

### 4.4 Linux 安装 Codex 的两个额外注意

- **老系统 glibc 兼容问题**：官方 Linux 发布包和 `@openai/codex` 对应的 Linux 平台包底层都已使用静态链接的 **musl** Rust 二进制（`*-unknown-linux-musl`）。如果 CentOS 7 / Ubuntu 18 等老系统里仍碰到 `GLIBC_2.xx not found`，先用 `which -a codex` 排查是不是命中了旧版残留，或直接从 GitHub Releases 手动下载对应架构的 `*-unknown-linux-musl.tar.gz` 静态包放进 PATH。
- **WSL 里装的话**，装的是 Linux 版，不是 Windows 版。Windows 与 WSL 的 PATH、认证和配置各自独立；要用 Windows 原生版就退出 WSL，在 PowerShell 里装。

## 五、Windows 安装 Codex（含桌面 App 与 IDE 插件入口）

### 5.1 官方脚本（推荐）

**开一个新的 PowerShell 窗口**再执行 —— 官方文档特意强调这句，因为在旧窗口里 PATH 刷新不到：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

`-ExecutionPolicy ByPass` 这一段是必须的：Windows 默认禁止运行下载来的脚本，不加这个参数会报「无法加载文件，因为在此系统上禁止运行脚本」。

如果默认下载源 `releases.openai.com` 超时，强制切到 GitHub Releases：

```powershell
$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex
```

验收（同样在新窗口里）：

```powershell
codex --version
```

### 5.2 npm 安装 Codex CLI（Windows）

```powershell
npm install -g @openai/codex
```

如果 PowerShell 报错指向 `npm.ps1` 的脚本执行策略，可以直接改用随附的 `npm.cmd` 绕过，不必全局放开执行策略：

```powershell
npm.cmd install -g @openai/codex
```

装完同样**重开 PowerShell**。Windows 上 PATH 缓存比较顽固，光 `refreshenv` 有时不管用。

### 5.3 winget 安装 Codex

```powershell
winget install -e --id OpenAI.Codex
```

注意加上 `-e --id` 精确指定包 ID，避免模糊匹配到同名无关包。这条适合公司电脑 —— winget 走微软源，很多企业网络只放行这个。

### 5.4 Windows 上我踩过的三个坑

1. **`codex` 敲了没反应，或更新后仍是旧版** → 大概率装了多个副本（例如独立安装器和 npm 混装）或被别名占位。在 PowerShell 里跑 `Get-Command codex -All` 和 `where.exe codex` 看实际命中的路径。
2. **PowerShell 里能用，cmd 里不能用** → 两个终端会话的 PATH 缓存独立，关掉重开；若报错指向 `codex.ps1`，npm 装的用户可先试 `codex.cmd --version`。
3. **公司电脑装完被 Defender 拦** → 加排除项，或者改用 winget 那条。

### 5.5 桌面 App（macOS / Windows）与 IDE 插件安装

如果你不想全程在终端里敲命令，另外两个官方入口装起来更简单：

- **Codex / ChatGPT 桌面 App（支持 macOS 与 Windows）**：
  - 直接从官方下载页 [chatgpt.com/download](https://chatgpt.com/download) 安装（Windows 也可通过 Microsoft Store 或 `winget install --id 9PLM9XGG6VKS -s msstore` 安装）；
  - 已装好 CLI 的用户，也可以在终端直接运行 `codex app` 呼出桌面端入口。登录同一 ChatGPT 账号后即可切换进 Codex 工作区。
- **IDE 插件（VS Code / Cursor / Windsurf）**：
  - 打开官方 [Codex IDE 扩展文档](https://developers.openai.com/codex/ide)，或直接在编辑器扩展市场搜索 **OpenAI Codex**，**核对发布者为 OpenAI** 后安装；
  - 装完点击侧边栏 Codex 图标，选「Sign in with ChatGPT」完成浏览器授权即可。
  - 注意：**CLI、桌面 App 和 IDE 插件各自独立更新**——执行 `npm install -g @openai/codex@latest` 不会顺带更新 VS Code 插件，插件需在编辑器扩展页里单独点 Update。

## 六、Codex 登录：ChatGPT 账号还是 API Key

装完第一次运行 `codex`，它会让你选登录方式。这是两条完全不同的账，别选错：

| | Sign in with ChatGPT | Sign in with API Key |
| --- | --- | --- |
| 花谁的钱 | 你的 ChatGPT 方案额度（Free / Go / Plus / Pro） | OpenAI Platform 账户余额，按 API 单价 |
| 能用云端功能吗 | 能（Codex Web、云端代码审查） | **不能**，云端功能不可用 |
| 适合什么 | 日常在本地写代码 | CI/CD、脚本、自动化 |

### 6.1 用 ChatGPT 账号登录

```bash
codex login
```

会打开浏览器，登录后自动回到终端。

**在服务器 / 没有浏览器的机器上**，用设备码登录：

```bash
codex login --device-auth
```

然后在浏览器里打开它给的链接，输入终端显示的一次性码。

### 6.2 用 API Key 登录

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

API Key 在 [platform.openai.com/api-keys](https://platform.openai.com/api-keys) 拿。

### 6.3 确认你登的是哪个账号

```bash
codex login status
```

我遇到过「明明开了 Plus，Codex 里额度是 0」——原因是 Google 登录和邮箱密码登录被系统当成两个账号，会员开在 A 上，Codex 登的是 B。这条命令能直接看出当前是哪个身份。

> 凭据存在 `~/.codex/auth.json`。**这个文件等于密码**，里面有 access token，不要提交到 git、不要贴聊天窗口。

来源：[Authentication 官方文档](https://learn.chatgpt.com/docs/auth)

## 七、Codex 怎么用：第一次跑起来的三个动作

装完了、登录了，接下来最常被问的就是「codex如何使用」。这里给三个立刻能做的动作，比翻文档快。

### 7.1 让它解释当前项目

```bash
cd 你的项目目录
codex
```

进入交互界面后，输入这句话：

```text
Tell me about this project
```

它会把目录结构、技术栈、入口文件说一遍。第一次运行时建议先做这个 —— 你能立刻判断它读的是不是对的那个目录，而不是在猜。

### 7.2 让它做一个最小的修改

比如「把 README 的第一行改成一句话介绍」。看着它改，注意它有没有先征得你同意 —— 默认配置下它会询问，这是好事，不要一上来就关掉授权。

### 7.3 看它怎么用工具

让它跑一次测试或 lint，观察它调用命令的过程。这一步是为了让你知道它的边界：它能跑的命令、能写的目录，都是你在 `/permissions` 里能设的；需要切模型时输入 `/model`（Plus / Pro 可在 `gpt-6.2-sol` 和 `gpt-6.2-astra` 等可用模型间切换）。

### 7.4 三条验收标准

装好了、跑起来了，怎么算真的成了？三条都满足才算：

1. 它能读出你项目里的文件，说出这是什么项目
2. 它给出的回答里，**引用了你项目里真实存在的文件名**
3. 输入 `/status`，能看到你的账号和当前额度

第 2 条是关键 —— 只回答「这是一个 Node 项目」不算，那是猜的；能说出 `package.json` 里具体的脚本名，才证明它真的读到了。

### 7.5 日常使用的三条习惯

我用了几个月觉得最值：

- **改之前先 commit**，让它有回滚点。官方的最佳实践文档也是这个建议。
- **一个任务一个会话**，别在同一个会话里连做三件不相关的事，上下文会互相污染、Token 消耗也会滚雪球。
- **`codex resume` 能找回上次的会话**，长任务断了不用从头讲。

命令参考：[CLI reference](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

## 八、装好了但额度不够：三种解法，按成本排

装完了、跑起来了，接下来最常见的第二个问题不是报错，是**跑两个任务就撞上限**。这件事我在另一篇里写过完整的触限记录，这里只给能立刻用的判断和三条解法。

先说两个必须知道的规则：
1. **Codex 没有单独会员，你的额度就是 ChatGPT 账号的档位额度。**
2. **2026 年 12 月起额度合并**：Plus、Pro 与 Business 账号中的 ChatGPT（高阶推理/Work/代理任务）与 Codex **合并进同一个按 Token 计量的共享额度池**，日常轻度问答用的 Instant 即时聊天不扣这份池子，统一在 ChatGPT「设置（Settings）→ 用量（Usage）」查看剩余与重置时间（来源：[Understanding ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)）。关于额度窗口与重置机制，也可以看这份 [Codex 额度查看与重置说明](https://www.pluscosmo.com/blog/codex-usage-limits-reset-guide)。

所以「额度不够」只有三种解法，按成本从低到高排：

| 解法 | 适合什么情况 | 成本 | 代价 |
| --- | --- | --- | --- |
| 拆任务 / 默认用 GPT-6.2 Sol / 关 Fast / 日常聊天切 Instant | 偶发触限，任务喂太大或误挂重型模型 | 0 | 要改自己的使用习惯 |
| 买官方 credits 补量 | 已是 Plus/Pro，只是某段时间峰值不够 | 按量 | 不换档位，credits 用完就没了 |
| 升档（Plus → Pro 100 / 200 / 500） | 同一层限制长期影响交付 | 月费 | 长期成本，且 Pro 也只能按月（Pro 无 5 小时短窗口；Pro 200 支持 Sol Ultrafast，Pro 500 支持全线 Ultrafast） |

**怎么判断你该走哪条**：连续记两周，看触限发生在哪一层。5 小时窗口反复撞 → 拆任务、改用 Sol、把轻问答留给 Instant 通常就够；每周窗口反复撞、每次都卡在交付线上 → 才是档位不够。我自己半年触限四次，只有一次真的接近「该升档」。

### 国内用户的实际问题：付款这一步就卡住了

上面三条解法，第一条不花钱，第二三条都要付美元。而国内常见的情况是**连付都付不出去**：

- 官网直接订阅要国际卡，国内发的卡经常被拒；而且官方支持地区列表不含中国大陆
- App Store 内购要外区 Apple ID，每次续费要切区
- 所以很多人最后走第三条路：**人民币原号代充**

我自己的账号一直用 [Plus宇宙](https://www.pluscosmo.com/codex) 的原号直充，档位和当日价在他们的 [套餐页](https://www.pluscosmo.com/shop)。留下来的原因很具体：

1. **充到自己账号、不需要密码**，只在自己账号里取一个临时 Session 填到对方 HTTPS 订单页
2. **自动充值档位 24 小时可处理**（人工档位 9:00–23:00），付完立刻有订单号，站内免登录可查进度，不是私聊口头承诺
3. **提供 30 天订阅质保，需要报销可开电子发票**，续费前后能拿订单号回账号里核对到期日，不会出现两份订阅同时计费

第一次跟着他们的 [图文教程](https://www.pluscosmo.com/guide) 走，四步加起来不到十分钟。

### 判断一个代充渠道靠不靠谱，只看三条

这条比上面哪个平台重要 —— 我踩过一次坑，退款拖了三天：

- **要密码、要短信/邮箱验证码、要 2FA 恢复码的** → 直接换。这是唯一一条我不会给第二次机会的
- **没有订单号、查不到进度的** → 谨慎。全靠私聊承诺的，出事没有凭证
- **要求转账到个人账户、绕过站内订单的「内部渠道」** → 不要付

> Session 在有效期内可能具有账号访问权限。只填在平台自己的 HTTPS 订单页，不要发到聊天窗口。完成后可以在 ChatGPT 设置里「退出所有设备」，让那个 Session 立即失效。

### 验收：只认官方账号内显示

付完钱不要凭订单状态判断。做两件事：

1. 用同一个账号登录官方 ChatGPT，「设置 → 账户」核对方案名称和到期日，「设置 → 用量」确认共享池生效
2. 回到 Codex 里跑一次 `/status`，确认当前登录账号与额度状态已刷新

两条都对上，才算这次交付结束。我每次都这么做，截图存着，售后时有据可依。

> 完整的档位对比、12 月统一 Token 共享池、触限记录和 10 类报错排查，见姊妹篇 [Codex 充值 / 额度指南](https://github.com/cc-studi0/codex-daichong)。

## 九、codex安装失败的 12 类报错，按这个顺序排查

### 9.1 装完 `codex: command not found` / `不是内部或外部命令`

装成功了但 PATH 没通。按顺序试：

```bash
# 先确认它到底装在哪
npm config get prefix            # npm 装的
ls ~/.local/bin | grep codex     # 官方脚本装的，macOS/Linux
where.exe codex                   # Windows

# 找到了就把那个目录加进 PATH，然后重开终端
export PATH="$HOME/.local/bin:$PATH"
```

**80% 的「codex安装失败」其实是这一条**，不是真装失败。

### 9.2 `EACCES: permission denied`

不要 `sudo`。见 4.2 节的两个办法。

### 9.3 公司网络装不了，脚本下载超时

三条路按顺序试：
- 用官方内置开关强制回落到 GitHub Releases：
  - macOS / Linux：`curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh`
  - Windows PowerShell：`$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex`
- 手动下二进制：[github.com/openai/codex/releases](https://github.com/openai/codex/releases)，选对应系统的包，解压后把可执行文件放进 PATH 里的任意目录
- 或者用 npm 走国内镜像：`npm install -g @openai/codex --registry=https://registry.npmmirror.com`

### 9.4 `GLIBC_2.xx not found`（Linux 老系统）

通常是命中了旧版或非静态链接的二进制。先用 `which -a codex` 清理多余旧副本，然后直接从 GitHub Releases 下载官方静态链接的 `*-unknown-linux-musl.tar.gz` 包（如 `codex-x86_64-unknown-linux-musl.tar.gz`），解压重命名为 `codex` 放进 PATH。

### 9.5 `npm ERR! engine node`（Node 版本过低）

`@openai/codex` 要求 Node 16+（建议 20 或 22 LTS）。`node -v` 看一下，用 nvm 或 fnm 升级后再装；不想折腾 Node 就直接改用 4.1 / 5.1 的官方独立脚本。

### 9.6 Windows 报「无法加载文件，因为在此系统上禁止运行脚本」

独立脚本加了 `-ExecutionPolicy ByPass` 还报的话，检查是不是组策略强制。临时绕过：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

如果是跑 `npm` 时报 `npm.ps1` 被拦，直接改用 `npm.cmd install -g @openai/codex` 即可。

### 9.7 装完 `codex` 能跑，但一登录就卡住

浏览器没弹出来。手动复制终端打印的那个链接到浏览器打开。服务器上用 `--device-auth`。

### 9.8 登录报 `localhost callback` 失败

Codex 登录要在本地起一个回调端口（默认 `localhost:1455`）。远程机器上用端口转发：

```bash
ssh -L 1455:localhost:1455 user@remote
```

### 9.9 Codex 额度显示 0，明明开过会员

账号不对。见 6.3 节，`codex login status` 看清楚当前身份，Google 登录和邮箱密码登录会被当成两个号。

### 9.10 `Error: ENOENT: no such file or directory, open '~/.codex/auth.json'`

还没登录过，或者用了 keyring 存储。先 `codex login`。

### 9.11 `codex` 一启动就退出，没有任何提示

可以按官方文档方式开启明文日志定位：

```bash
codex -c log_dir=./.codex-log
# 接着查看 ./.codex-log/codex-tui.log；也可配合 RUST_LOG=debug 排查
```

登录相关问题也可检查 `~/.codex/log/codex-login.log`。把 `codex --version` 和 `codex --help` 的输出一起记下来，能跑说明二进制没问题，多半是配置或凭据异常。

### 9.12 装了两个版本，行为不对

很常见：brew / 独立脚本 / winget 装过一个，npm 又装过一个，PATH 里先命中的是旧的。

```bash
which -a codex          # macOS / Linux 列出所有
# Windows PowerShell: Get-Command codex -All; where.exe codex
codex --version         # 看当前用的是哪个
```

先把多余的卸掉（`brew uninstall --cask codex`、`npm uninstall -g @openai/codex` 或 `winget uninstall OpenAI.Codex`），只留一个渠道。

## 十、Codex 更新命令与卸载

### Codex 更新命令

装的时候用什么方式，更新就用同一渠道（**CLI 更新不会同时更新 VS Code 扩展或桌面 App**）：

```bash
# 官方脚本（macOS / Linux）
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# npm（建议显式带 @latest）
npm install -g @openai/codex@latest

# Homebrew（macOS）
brew upgrade --cask codex
```

```powershell
# Windows 官方脚本
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"

# Windows winget
winget upgrade OpenAI.Codex
```

更新后重开终端，运行 `codex --version` 核对版本号。

### 卸载

```bash
npm uninstall -g @openai/codex     # npm 装的
brew uninstall --cask codex        # brew 装的
# Windows winget: winget uninstall OpenAI.Codex
rm -rf ~/.codex                    # 清配置和凭据（可选，删了就等于退出登录）
```

`~/.codex` 里有 `auth.json`（凭据）和 `config.toml`（配置）。只卸程序不删这个目录，重装后还是登录状态。

## 十一、Codex 安装常见问题 FAQ

**Q1：安装要花多少钱？**
装本身免费。用起来才涉及钱，而且分两条账：ChatGPT 会员额度，或者 API 按量付费。Free 账号也能装、也能在桌面端轻量体验，完整 CLI 与更高额度建议 Plus 起步。

**Q2：国内网络能装吗？**
能装，但默认源可能超时。官方脚本可以加 `CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false` 切 GitHub Releases，npm 可以走国内镜像（见 9.3 节）。装完之后登录和运行仍需要网络能正常访问 OpenAI。

**Q3：Windows 必须装 WSL 吗？**
不必须。官方有原生 Windows 版安装脚本、npm 和 winget 包。但如果你本来就在 WSL 里写代码，装 Linux 版更顺手；两边环境独立，别混着用。

**Q4：装完占用多少空间？**
CLI 本体不大（几十 MB 量级）。真正占空间的是它跑起来时的缓存和会话记录，在 `~/.codex` 下。

**Q5：桌面 App、IDE 插件和 CLI 要都装吗？**
不用。桌面 App 现已支持 macOS 和 Windows，三者共享登录账号与套餐额度，按习惯装一个主入口就够日常用。不想碰命令行选桌面 App 或 IDE 插件，要接脚本和终端工作流选 CLI。

**Q6：装好了，怎么知道额度还剩多少？额度不够了怎么办？**
CLI 里输入 `/status`，更准确的合并共享池余量看 ChatGPT「设置 → 用量」。两者刷新节奏不同，判断额度以用量页面为准。真的不够用、或者卡在付款这一步，看第八节的三种解法。

**Q7：装完能直接用 GPT-6.2 吗？**
取决于你的 ChatGPT 方案，不是取决于装的是哪个安装渠道。GPT-6.2 Astra / Sol 目前开放给 Plus、Pro、Business 等付费档位（Free 和 Go 暂未开放），CLI 会话里输入 `/model` 可查看和切换当前账号可用模型。

**Q8：公司电脑装不上，有什么办法？**
优先试 `winget install -e --id OpenAI.Codex`（走微软源）。不行的话试 9.3 节的 GitHub Releases 回退开关或手动下载二进制放 PATH。还不行就只有找 IT 加白名单 —— 这类拦截通常按域名走，不是按程序走。

---

## 免责声明

- 本文整理官方公开文档与本人实际操作记录，命令与链接以 [官方 Codex 文档](https://learn.chatgpt.com/docs/cli) 为准；官方随时可能调整安装方式或参数。
- 带「我」的部分是个人经验，不代表每个人环境相同。
- 本仓库采用 [MIT](LICENSE) 许可，转载请注明出处。

---

*📅 最后核验：2026-12-03 · 官方页面若已变化，以官方为准。*

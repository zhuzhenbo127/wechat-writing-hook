# WeChat Writing Hook 安装指南

这份文档用于安装 `wechat-writing-hook` 这个 Codex skill。

安装过程不需要复制粘贴 `SKILL.md` 正文。用户只需要从 GitHub 拉取仓库，再把 `wechat-writing-hook` 文件夹放到本机 Codex skills 目录。

## 仓库结构

GitHub 仓库建议保持这个结构：

```text
<repo>/
└── wechat-writing-hook/
    ├── SKILL.md
    └── references/
        ├── topic.md
        ├── title.md
        ├── theme.md
        ├── material.md
        ├── structure.md
        ├── story-structure.md
        ├── style.md
        ├── quotes.md
        └── checklist.md
```

仓库地址：

```text
https://github.com/zhuzhenbo127/wechat-writing-hook.git
```

如果是私有仓库，请先确认当前账号有访问权限。

## macOS 安装

### 1. 确认已安装 Git

打开终端，执行：

```bash
git --version
```

如果没有安装 Git，系统会提示安装 Command Line Tools。按提示安装即可。

### 2. 拉取 skill 仓库

```bash
rm -rf /tmp/wechat-writing-hook-skill
git clone https://github.com/zhuzhenbo127/wechat-writing-hook.git /tmp/wechat-writing-hook-skill
```

如果仓库是私有仓库，推荐先登录 GitHub CLI：

```bash
gh auth login
gh repo clone zhuzhenbo127/wechat-writing-hook /tmp/wechat-writing-hook-skill
```

### 3. 安装到 Codex skills 目录

```bash
mkdir -p ~/.codex/skills
rm -rf ~/.codex/skills/wechat-writing-hook
cp -R /tmp/wechat-writing-hook-skill/wechat-writing-hook ~/.codex/skills/
```

### 4. 检查是否安装成功

```bash
ls ~/.codex/skills/wechat-writing-hook
```

看到 `SKILL.md` 和 `references` 文件夹，即表示文件已放到正确位置。

然后重启 Codex 或开启一个新的 Codex 会话，让 skill 被重新加载。

## Windows 安装

以下命令请在 PowerShell 中执行。

### 1. 确认已安装 Git

```powershell
git --version
```

如果没有安装 Git，请先安装 Git for Windows：

```text
https://git-scm.com/download/win
```

### 2. 拉取 skill 仓库

```powershell
$repo = "https://github.com/zhuzhenbo127/wechat-writing-hook.git"
$tmp = Join-Path $env:TEMP "wechat-writing-hook-skill"

if (Test-Path $tmp) {
  Remove-Item -Recurse -Force $tmp
}

git clone $repo $tmp
```

如果仓库是私有仓库，推荐先登录 GitHub CLI：

```powershell
gh auth login
gh repo clone zhuzhenbo127/wechat-writing-hook $tmp
```

### 3. 安装到 Codex skills 目录

```powershell
$skillsDir = Join-Path $env:USERPROFILE ".codex\skills"
$target = Join-Path $skillsDir "wechat-writing-hook"

New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null

if (Test-Path $target) {
  Remove-Item -Recurse -Force $target
}

Copy-Item -Recurse -Force "$tmp\wechat-writing-hook" $target
```

### 4. 检查是否安装成功

```powershell
Get-ChildItem "$env:USERPROFILE\.codex\skills\wechat-writing-hook"
```

看到 `SKILL.md` 和 `references` 文件夹，即表示文件已放到正确位置。

然后重启 Codex 或开启一个新的 Codex 会话，让 skill 被重新加载。

## 更新 skill

以后如果 GitHub 仓库里的 skill 更新了，重新执行对应系统的安装命令即可。

安装命令会先删除本地旧版本，再复制 GitHub 拉取的新版本。

## 使用方式

安装完成后，可以在 Codex 里直接提出类似需求：

```text
用 wechat-writing-hook 帮我把这个公众号选题整理成写作框架
```

或者：

```text
帮我检查这篇公众号文章有没有 AI 味、硬广感和标题党问题
```

这个 skill 只提供公开层面的公众号写作框架和边界，不包含完整内部生产流程。

## 常见问题

### 1. 安装后没有生效

优先检查：

- `wechat-writing-hook` 文件夹是否直接放在 `.codex/skills/` 下。
- `SKILL.md` 是否在 `wechat-writing-hook` 文件夹的第一层。
- 是否已经重启 Codex 或开启新会话。

正确路径应类似：

macOS：

```text
~/.codex/skills/wechat-writing-hook/SKILL.md
~/.codex/skills/wechat-writing-hook/references/topic.md
```

Windows：

```text
C:\Users\<你的用户名>\.codex\skills\wechat-writing-hook\SKILL.md
C:\Users\<你的用户名>\.codex\skills\wechat-writing-hook\references\topic.md
```

### 2. 私有仓库 clone 失败

通常是 GitHub 权限或登录状态问题。

可以先执行：

```bash
gh auth status
```

如果未登录或 token 失效，重新执行：

```bash
gh auth login
```

Windows PowerShell 同样适用。

### 3. 不想安装 GitHub CLI

公开仓库不需要 GitHub CLI，只需要 Git 即可。

私有仓库建议使用 GitHub CLI，因为认证更稳定，也不需要手动处理 token。

# codex-remote-claude-deploy

我自己的一套**部署配方**:在一台常驻 Linux 机器上,把
[`kxn/codex-remote-feishu`](https://github.com/kxn/codex-remote-feishu)
跑成**两个互相隔离的常驻实例**——一个走 Codex、一个走 **Claude(Cloud-Claude)**——
并接上**飞书语音转写(STT)**。

> 这样就能直接在飞书里接管工作区、切换会话、继续对话、发图、停当前回合,手机上也能用。

---

## ⚠️ 归属与许可(务必先读)

- **核心程序不是我写的**,来自 [`kxn/codex-remote-feishu`](https://github.com/kxn/codex-remote-feishu),
  版权归原作者。**本仓库只包含我自己的部署配置和文档**,不包含上游源码,也不分发其编译产物。
- 截至本文,上游仓库**没有任何开源许可证(no LICENSE)**。在该状态下默认是
  "保留所有权利",请**自行前往上游仓库获取并按其条款使用/编译**程序本身。
- 因此本仓库**有意不提供二进制**(见 `.gitignore` 里忽略了 `bin/`)。请从上游自行获得 `codex-remote`。
- 我自己写的这部分配置/脚本/文档,你可以随意参考使用。

---

## 这套部署「改造」了什么

`codex-remote-feishu` 原生就同时支持 Codex 和 Claude 两种后端,**Claude 不是我加的**。
我做的是**部署层**的事:

1. **同一个二进制、两个隔离实例**——通过 `XDG_CONFIG_HOME / XDG_DATA_HOME / XDG_STATE_HOME`
   三件套把第二个实例的配置/数据/状态整体重定向到 `*-claude` 变体目录,再配一套独立端口,
   于是 Codex 实例和 Claude 实例互不干扰、各自常驻。
2. **Claude 实例默认走 Claude 后端**:`CODEX_REMOTE_DEFAULT_SURFACE_BACKEND=claude`。
3. **飞书语音转写**:用 systemd drop-in 注入 `STT_OPENAI_BASE_URL / STT_OPENAI_API_KEY`,
   语音消息自动转文字。

### 两个实例的端口分配(示例)

| 用途        | Codex 实例 | Claude 实例 |
|-------------|-----------|-------------|
| relay       | 9500      | 9600        |
| admin       | 9501      | 9601        |
| tool        | 9502      | 9602        |
| externalAccess | 9512   | 9612        |
| pprof       | 17501     | 17601       |

---

## 目录结构

```
config/config.example.json                 # 脱敏后的 Claude 实例配置模板
systemd/codex-remote-claude.service        # 隔离实例的 systemd user 单元
systemd/codex-remote-claude.service.d/
    stt.conf.example                       # 语音转写密钥 drop-in 模板
```

> 真实的 `config.json` / `stt.conf` 含密钥,已在 `.gitignore` 中忽略,**永远不要提交**。

---

## 部署步骤(概要)

1. 从 [上游仓库](https://github.com/kxn/codex-remote-feishu) 获取并编译 `codex-remote`,
   放到 `~/.local/share/codex-remote-claude/bin/`。
2. `cp config/config.example.json ~/.config/codex-remote-claude/codex-remote/config.json`,
   填入你的**飞书 App ID / App Secret**。
3. `cp systemd/codex-remote-claude.service ~/.config/systemd/user/`,把里面的 `/home/admin`
   全部替换为你的 `$HOME`。
4. (可选语音)`cp .../stt.conf.example .../stt.conf` 并填入真实 STT 密钥。
5. `systemctl --user daemon-reload && systemctl --user enable --now codex-remote-claude`
6. 想同时跑 Codex 实例,复制一份去掉 `-claude` 后缀、改用 95xx 端口、并去掉
   `CODEX_REMOTE_DEFAULT_SURFACE_BACKEND` 即可。

---

## 安全须知

- 配置里的飞书 `appSecret`、`stt.conf` 里的 API key 是**敏感凭据**,绝不入库。
- `*.identity.json`、`*-mcp.json`(含 Bearer token)、`*.pid`、`*.lock`、会话状态文件
  都是**每台机器自动生成**的运行时数据,已忽略。
- 各服务默认只监听 `127.0.0.1`;对外访问走上游自带的 `trycloudflare` 临时隧道。

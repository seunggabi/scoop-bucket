# scoop-bucket

[Scoop](https://scoop.sh) bucket for seunggabi tools.

```powershell
scoop bucket add seunggabi https://github.com/seunggabi/scoop-bucket
scoop install agent-kakao
```

| App | Description |
|---|---|
| [agent-kakao](https://github.com/seunggabi/agent-kakao) | KakaoTalk for Windows as a CLI and MCP server for AI agents, with allowlisted rooms and send limits. Installs the standalone `agent-kakao.exe` (no Python needed). |

> **agent-kakao is available from v1.2.0.** Earlier releases have no exe, so `bucket/agent-kakao.json` appears here when v1.2.0 is released. Until then, `scoop install agent-kakao` finds nothing; install with pip or pipx as described in the [agent-kakao README](https://github.com/seunggabi/agent-kakao#install).

Update with `scoop update agent-kakao`.

Manifests live in `bucket/`. Each tool's release workflow rewrites its manifest (version, url, hash) on every stable release. For agent-kakao the source is [`packaging/scoop/agent-kakao.json`](https://github.com/seunggabi/agent-kakao/blob/main/packaging/scoop/agent-kakao.json).

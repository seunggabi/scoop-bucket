# scoop-bucket

[Scoop](https://scoop.sh) bucket for seunggabi tools.

```powershell
scoop bucket add seunggabi https://github.com/seunggabi/scoop-bucket
scoop install agent-kakao
```

| App | Description |
|---|---|
| [agent-kakao](https://github.com/seunggabi/agent-kakao) | KakaoTalk for Windows as a CLI and MCP server for AI agents, with allowlisted rooms and send limits. Installs the standalone `agent-kakao.exe` (no Python needed). |

Update with `scoop update agent-kakao`.

Manifests live in `bucket/`. Each tool's release workflow rewrites its manifest (version, url, hash) on every stable release. For agent-kakao the source is [`packaging/scoop/agent-kakao.json`](https://github.com/seunggabi/agent-kakao/blob/main/packaging/scoop/agent-kakao.json).

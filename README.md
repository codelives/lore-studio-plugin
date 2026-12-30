# Lore Studio · 로어 스튜디오

[Lore Studio](https://loretake.com) helps authors turn a manuscript into a narrated audiobook.
Connect your own Lore account to review chapters, choose voices for characters, find sound
effects and manage production from an AI assistant.

로어 계정으로 연결한 뒤 작품별 제작 현황을 확인하고, 배역에 어울리는 목소리와 효과음을 찾아보세요.
녹음이나 영상 생성에는 제작 크레딧이 들 수 있습니다. 연결 방법은 아래에서 선택하세요.

## Connect

Use one method per client. In the sign-in window, check the Lore workspace and requested permissions before granting access.

| Client | Install |
|---|---|
| MCP client with remote HTTP and OAuth | Add `https://loretake.com/api/mcp` as a remote server named **Lore Studio**. |
| Gemini CLI | `gemini extensions install https://github.com/codelives/lore-studio-plugin` |
| Claude Code | `claude plugin marketplace add codelives/lore-studio-plugin` then `claude plugin install lore-studio@loretake` |
| Codex CLI | `codex plugin marketplace add codelives/lore-studio-plugin` then `codex plugin add lore-studio@loretake` |

These are direct installation methods. Availability in each product’s public directory is managed separately.
Clients that support custom remote servers can use the following configuration when they accept the `mcpServers` format.

```json
{
  "mcpServers": {
    "lore-studio": {
      "type": "http",
      "url": "https://loretake.com/api/mcp"
    }
  }
}
```

## Google Antigravity

Download the [Antigravity package](https://github.com/codelives/lore-studio-plugin/raw/refs/heads/main/downloads/lore-studio-antigravity.zip)
from this repository. Unzip it to a new directory, enter that directory and run
`agy plugin validate . --strict`. Install it with `agy plugin install .`.
The package contains a native Antigravity manifest, one remote server configuration, this guide and the Lore icon.

## Try a read-only request first

- “내 작품을 보여주고, 첫 작품의 회차별 제작 상태를 정리해 줘. 변경하지 마.”
- “Show the Korean voices I can preview for this character. Leave the cast unchanged.”
- “Find sound effects for a windy night. Show me the available options.”

## Permissions and costs

The connector includes tools for reading and editing workspace data. It can also initiate paid production,
replace or remove content, and manage releases on eligible connected channels.
Review the target work, chapter and cost estimate before authorizing a job.
Use only material you have the right to produce and distribute.
An existing Lore account and suitable workspace permissions are required. See [pricing](https://loretake.com/pricing).
Certain integrations, including new YouTube channel connections, may be restricted during review.

Sign in through Lore’s OAuth screen. Never paste passwords, access tokens or API keys into a prompt.
To disconnect, open [Studio → AI 연결](https://loretake.com/studio/ai) and disconnect the relevant client.
Removing a connection does not undo prior edits or published work.

[Support](https://loretake.com/contact) · [Privacy](https://loretake.com/privacy) · [Terms](https://loretake.com/terms)

# SoterAI Public SDKs & Integrations

Canonical public repository for SoterAI open-source client SDKs, local PII/MCP tooling, framework middlewares, and n8n community node.

- **Website & Docs:** https://soterai.in/docs
- **Benchmarks & Honest Limitations:** https://soterai.in/benchmarks
- **Remote MCP Endpoint:** `https://soterai.in/api/mcp`
- **Security Policy:** [SECURITY.md](SECURITY.md)

## Packages & Licenses

Each package carries its own `LICENSE` file; the repository root license is **Apache-2.0** unless noted per package below:

| Package | Path | Registry | License | Execution Boundary |
|---|---|---|---|---|
| `@soterai/core` | [`packages/sdk`](packages/sdk) | npm | Apache-2.0 | Hosted API (`https://api.soterai.in`) or Self-Hosted VPC |
| `soter` | [`packages/python-sdk`](packages/python-sdk) | PyPI | Apache-2.0 | Hosted API or Self-Hosted VPC |
| `soter-go` | [`packages/go-sdk`](packages/go-sdk) | Go module | Apache-2.0 | Hosted API or Self-Hosted VPC |
| `soter-pii` | [`packages/soter-pii`](packages/soter-pii) | npm | Apache-2.0 | **100% Local** (zero network calls) |
| `@soterai/mcp-server` | [`packages/mcp-server`](packages/mcp-server) | npm | Apache-2.0 | **Local** config audit + optional hosted ML scan |
| `@soterai/mcp-gateway` | [`packages/mcp-gateway`](packages/mcp-gateway) | npm | MIT | **Local** proxy/policy + optional hosted scan |
| `@soterai/langchain-middleware` | [`packages/langchain-middleware`](packages/langchain-middleware) | npm | Apache-2.0 | Calls configured SoterAI endpoint |
| `@soterai/llamaindex-middleware` | [`packages/llamaindex-middleware`](packages/llamaindex-middleware) | npm | Apache-2.0 | Calls configured SoterAI endpoint |
| `@soterai/vercel-ai-sdk-middleware` | [`packages/vercel-ai-sdk-middleware`](packages/vercel-ai-sdk-middleware) | npm | Apache-2.0 | Calls configured SoterAI endpoint |
| `n8n-nodes-soterai` | [`packages/integrations/n8n`](packages/integrations/n8n) | npm | MIT | Local deterministic mode or Hosted/Self-Hosted API |

## Local vs. Hosted Execution & Data Flow

We keep the boundary between local execution and hosted calls explicit:

1. **Runs 100% locally (no data leaves the machine, no API key needed):**
   - `soter-pii`: Deterministic PII and secret redaction (including India DPDP entities: Aadhaar, PAN, GSTIN, UPI) directly in-process.
   - `@soterai/mcp-server` (`soterai_audit_mcp_config`): Audits local `mcp.json` configurations offline.
   - `n8n-nodes-soterai` (Local Engine mode): Deterministic prompt-injection, jailbreak, and PII checks inside the n8n worker.

2. **Calls the configured SoterAI API (hosted `https://api.soterai.in` by default, or your Self-Hosted Docker/VPC `baseUrl`):**
   - `@soterai/core`, `soter` (Python), `soter-go`, and the LangChain / LlamaIndex / Vercel AI SDK middlewares send the prompt/output text you pass to `guardInput()`, `guardOutput()`, or `guardStream()` to the configured `baseUrl` for deterministic + `SoterLLM v21` ML evaluation.
   - **Credentials required:** `SOTERAI_API_KEY` (free or paid key from https://soterai.in/signup) for authenticated `/api/guard/*` endpoints. Public `https://soterai.in/api/mcp` and `https://soterai.in/playground` do not require an API key to test.
   - **Data minimization:** Never submit real production secrets to a hosted test endpoint; use synthetic data for evaluation or point `baseUrl` at a self-hosted VPC deployment.

## Quickstart

### Node.js / TypeScript (`@soterai/core`)
```bash
npm install @soterai/core
```
```ts
import { SoterClient } from "@soterai/core";

const soter = new SoterClient({
  apiKey: process.env.SOTERAI_API_KEY,
  // Optional: point to your self-hosted VPC instance
  // baseUrl: "https://guard.internal.company.com",
});

const decision = await soter.guardInput({ text: userPrompt });
if (decision.action === "BLOCK") {
  throw new Error(decision.userMessage);
}
```

### Python (`soter`)
```bash
pip install soter
```
```python
import os
from soter import SoterClient

client = SoterClient(api_key=os.environ["SOTERAI_API_KEY"])
result = client.guard_input(user_prompt)
```

### Local Offline PII Redaction (`soter-pii`, zero network)
```bash
npm install soter-pii
```

### Local MCP Server (`@soterai/mcp-server`)
```bash
npx -y @soterai/mcp-server
```

## Proprietary Components (Not in This Repository)

The hosted SoterAI SaaS control plane, web dashboard, and `SoterLLM` model weights are proprietary and maintained in a separate private repository. Public benchmark methodology, zero-overlap evaluation scores, and known limitations are published at https://soterai.in/benchmarks.

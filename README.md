# Reusable Asset Toolkit

A toolkit that helps developers discover and reuse code assets across the organization.

Source code is parsed into an AST via tree-sitter, chunked into meaningful units, and enriched with LLM-generated metadata. The resulting index powers hybrid search (vector + keyword) exposed through a CLI and an MCP server, so developers can find relevant code directly inside AI coding assistants (Kiro, Claude Code, etc.).

## Problems We Solve

- Good code patterns, utilities, and templates exist inside the organization but are hard to discover and rarely reused
- Wiki documentation is inconvenient to reference at coding time
- Searching for existing code requires leaving the coding workflow

## How It Helps

- Code is automatically chunked and indexed with LLM-generated descriptions, making it searchable by intent rather than exact keywords
- MCP integration lets AI coding assistants search and retrieve code directly — developers can discover snippets and ask about implementation ideas without leaving their workflow
- Hybrid search (vector + keyword) surfaces relevant snippets even from unfamiliar repositories

## Workspace Layout

An Nx + pnpm workspace. The Rust-based `rat` toolkit and the TypeScript AWS CDK infrastructure live side by side.

```
packages/
├── rat/        # Rust workspace (CLI, API, Lambda, core logic)
├── infra/      # AWS CDK stacks (network, auth, storage, application)
└── common/     # Shared CDK constructs
```

### `rat` crates

| Crate | Description |
|-------|-------------|
| `rat-core` | Core logic: Git integration, tree-sitter chunking, DB models |
| `rat-cli` | User-facing CLI (ingest, search, chunk, mcp, etc.) |
| `rat-api` | Lambda handler invoked directly for search/list APIs |
| `rat-lambda` | Consumer Lambda that processes SQS messages |
| `rat-migration` | Aurora PostgreSQL migration runner |

### `rat-cli` commands

- `configure`, `login` — profile setup and Cognito authentication
- `ingest` — parse and chunk a local Git repo, then ship it to the API (incremental / `--force`)
- `chunk` — preview tree-sitter chunking output locally
- `list`, `search`, `status` — browse indexed repos/snippets and run hybrid search
- `purge` — delete all data for a repo
- `mcp` — run as an MCP server

### `infra` stacks

| Stack | Description |
|-------|-------------|
| `network-stack` | VPC, NAT Gateway, Flow Logs |
| `auth-stack` | Cognito User Pool, Identity Pool, IAM roles |
| `storage-stack` | Aurora PostgreSQL Serverless v2 (pgvector), RDS Proxy, KMS |
| `application-stack` | Lambda functions (API, Ingest Consumer, Migration), SQS |

## Architecture

![Architecture](./docs/architecture.drawio.svg)

## Ingestion Pipeline

![Ingestion Pipeline](./docs/ingest.drawio.svg)

For design details see [packages/rat/README.md](./packages/rat/README.md).

### tree-sitter based code chunking

tree-sitter parses source files into an AST and splits them by language into meaningful units (functions, classes, structs, etc.).

| Language | Extracted nodes |
|----------|-----------------|
| Rust | `function_item`, `impl_item`, `struct_item`, `enum_item`, `trait_item`, `macro_definition`, `type_item` |
| TypeScript/TSX | `function_declaration`, `class_declaration`, `export_statement`, `lexical_declaration` |
| JavaScript | Same as TS (plus `require()`-style import detection) |
| Python | `function_definition`, `class_definition`, `decorated_definition` |
| Go | `function_declaration`, `method_declaration`, `type_declaration` |
| Java | `method_declaration`, `class_declaration`, `interface_declaration`, `enum_declaration` |

Chunking behavior:

1. **Top-level declaration extraction**: each target node becomes its own chunk.
2. **Attribute/decorator merging**: attributes sitting above a declaration (`#[derive]`, `@Injectable()`, `@dataclass`, …) are folded into the chunk.
3. **Doc comment merging**: doc comments directly above a declaration (`///`, `/** */`, `#`) are folded into the chunk.
4. **Import filtering**: only the imports each chunk actually uses are kept on it.
5. **Coverage fill**: code not covered by any extracted chunk is collected into separate chunks (split on blank lines when it exceeds 200 lines).

```bash
rat chunk <path/to/file>
```

### Supported repository types

Only **Git repositories** are supported today. `git2` (libgit2 bindings) pulls the tracked file list so that `.gitignore` rules naturally decide what gets indexed. Plain directories and other VCS backends are not supported yet.

## Search & MCP Surface

- Hybrid search combining vector (embedding) and keyword ranking
- The same search is exposed through both the `rat search` CLI and the `rat mcp` MCP server
- MCP tools: `search`, `search_repos`, `list_repos`

AI assistants call these MCP tools to inject relevant snippets into the conversation context, grounding code generation in validated patterns.

## Access Control

Both the MCP server and the API enforce Cognito authentication.

## Running

Prebuilt `rat` binaries are not distributed (aws-samples policy), so build the
CLI from source.

```sh
cd packages/rat
cargo build --release -p rat-cli
# binary: target/release/rat
```

See [docs/BUILD.md](./docs/BUILD.md) for prerequisites and detailed build steps.

### Infrastructure deployment

Deploy the AWS CDK stacks before using the CLI. The stacks must be deployed in dependency order, but `--all` handles this automatically.

```sh
# 1. Install dependencies
pnpm install

# 2. Bootstrap CDK (one-time per AWS account/region)
pnpm nx bootstrap @idp-code/infra

# 3. Deploy all stacks
pnpm nx deploy @idp-code/infra --all
```

Four stacks are deployed in order: **NETWORK → STORAGE → AUTH → APPLICATION**.

After deployment, note the Cognito resource values for `rat configure`. The remaining resource endpoints are resolved dynamically via SSM parameters.

### Initial setup

```sh
# 1. Configure server endpoints and profile
rat configure
```

`rat configure` prompts for AWS Region, Cognito Domain, App Client ID, Identity Pool ID, and User Pool ID. Use the values from your CDK deployment outputs.

```
> rat configure
Configuring profile: default
✔ AWS Region · <region>
✔ Cognito Domain · <your-domain>.auth.<region>.amazoncognito.com
✔ Cognito App Client ID · <app-client-id>
✔ Cognito Identity Pool ID · <region>:<identity-pool-id>
✔ Cognito User Pool ID · <region>_<user-pool-id>
Configuration saved to ~/.config/rat/config.toml
```

To keep multiple profiles, pass `--profile <name>` to any command (default: `default`).

```sh
# 2. Log in via Cognito (browser-based OIDC PKCE)
rat login
```

```
> rat login
Logging in (profile: default)...
Opening browser for authentication...
URL: https://<your-domain>.auth.<region>.amazoncognito.com/oauth2/authorize?response_type=code&client_id=<app-client-id>&redirect_uri=http%3A%2F%2Flocalhost%3A9876%2Fcallback&scope=openid%20profile%20email&code_challenge=<challenge>&code_challenge_method=S256
Login successful. Credentials saved.
```

```sh
# 3. Initialize the database schema (required once after first CDK deployment)
rat migration
```

`rat migration` invokes the Migration Lambda function to run database schema migrations on the Aurora PostgreSQL instance. This is a one-time step needed before any other commands.

### Indexing and searching

```sh
# Ingest a Git repo (detects the repo root automatically)
# First run performs a full index; subsequent runs are incremental,
# comparing Git tree hashes and only updating changed files
rat ingest .

# Force full re-index regardless of state
rat ingest . --force
```

```
> rat ingest .
[1/92] packages/frontend/src/components/ResultsTable.tsx
[2/92] packages/frontend/src/lib/api.ts
...
[92/92] vitest.workspace.ts
395 chunks from 92 files sent.
Finalizing repo state at <tree-hash> (generating description from README)...
```

To exclude files from indexing, create a `.ratignore` file in the repository root. The format is the same as `.gitignore`.

```
**/fixtures/
**/tests/
```

```sh
# List indexed repos
rat list
```

```
REPO_ID                                      BRANCH   COMMIT     FILES   SNIPPETS
github.com/aws-samples/bedrock-chat          v3       a3a09067   265     1555
Bedrock Chat is a multilingual generative AI platform powered by Amazon Bedrock...

github.com/aws-samples/sample-aws-idp-pipeline   main   18be4672   489    2703
This repository is an AI-powered Intelligent Document Processing (IDP) platform...
```

```sh
# Check SQS queue status
rat status
```

```
> rat status
Queue: https://sqs.<region>.amazonaws.com/<account-id>/<queue-name>
  Visible   : 430
  In-flight : 6
  Delayed   : 0
```

```sh
# Search code snippets (default scope=code)
rat search "sqs cdk"

# Repo-level search
rat search "unsturctured docuemnt analytics service" --scope repo

# Restrict to a single repo
rat search "retry logic" --repo-id git@gitlab.example.com:team/my-service.git

# Purge all data for a repo
rat purge <repo_id>
```

```
> rat search "sqs cdk"
// WebSocket Message Queue
const websocketMessageQueue = new Queue(this, 'WebsocketMessageQueue', {
  queueName: 'idp-v2-websocket-message-queue',
  visibilityTimeout: Duration.minutes(5),
  deadLetterQueue: {
    queue: websocketMessageDlq,
    maxReceiveCount: 3,
  },
});
...
```


### Preview tree-sitter chunking

```sh
rat chunk path/to/file.ts
```

## MCP Server Configuration

`rat mcp` runs as a stdio MCP server and exposes the following tools:

- `search` — hybrid search over code snippets and docs
- `search_repos` — repository search
- `list_repos` — list indexed repositories

### Claude Code

Add to `~/.claude.json` or the project-level `.mcp.json`.

```json
{
  "mcpServers": {
    "rat": {
      "command": "/absolute/path/to/rat",
      "args": ["mcp"]
    }
  }
}
```

To pin a profile, set `args` to `["mcp", "--profile", "<name>"]`.

### Kiro

Register at the workspace level in `.kiro/settings/mcp.json`, or at the user level in `~/.kiro/settings/mcp.json`. If both exist, the workspace config takes precedence and the two are merged.

```json
{
  "mcpServers": {
    "rat": {
      "command": "/absolute/path/to/rat",
      "args": ["mcp"]
    }
  }
}
```

Tool names listed in `autoApprove` are executed without per-call confirmation. To pin a profile, change `args` to `["mcp", "--profile", "<name>"]`.

![rat mcp](./docs/mcp.svg) 

### Note

Run `rat login` to obtain a Cognito token **before** invoking MCP tools. Access tokens are automatically refreshed using the stored refresh token; if the refresh token itself expires, log in again.

## Remote MCP (HTTP + OAuth)

A hosted MCP server runs on AWS AgentCore Gateway, fronted by a Dynamic Client Registration (DCR) OAuth proxy backed by Cognito. Use this when you don't want to install the `rat` binary locally.

**Endpoint**: `<DCR_PROXY_API_GATEWAY_ENDPOINT>/mcp` (replace with the API Gateway endpoint output by the DCR proxy stack)

Each client must use a fixed callback port — Cognito validates `redirect_uri` by exact string match. The port/URL used by each client below must match a callback URL registered on the Cognito App Client (configured in `packages/infra/src/stacks/mcp-stack.ts`); update both sides together if you want to change them.

### Claude Code

```sh
claude mcp add --transport http --callback-port <PORT> rat \
  <DCR_PROXY_API_GATEWAY_ENDPOINT>/mcp
```

`--callback-port <PORT>` is required — Claude Code uses random ports by default and OAuth will fail with `redirect_mismatch` otherwise. `<PORT>` must match the Cognito App Client callback URL `http://localhost:<PORT>/callback`.

### Kiro CLI

Add to `~/.kiro/settings/mcp.json` (user) or `.kiro/settings/mcp.json` (workspace):

```json
{
  "mcpServers": {
    "rat": {
      "type": "http",
      "url": "<DCR_PROXY_API_GATEWAY_ENDPOINT>/mcp",
      "oauth": {
        "redirectUri": "http://127.0.0.1:<PORT>"
      }
    }
  }
}
```

`oauth.redirectUri` is required — Kiro CLI assigns a random ephemeral port otherwise. `<PORT>` must match the Cognito App Client callback URL `http://127.0.0.1:<PORT>` (no trailing slash, no path).

### Claude Desktop / claude.ai

Add as a Custom Connector:

- **Server URL**: `<DCR_PROXY_API_GATEWAY_ENDPOINT>/mcp`

No port configuration needed — Anthropic uses the hosted callback `https://claude.ai/api/mcp/auth_callback`, which is pre-registered.

### Auth flow

On first call the client opens a browser for Cognito login, then exchanges the authorization code for a JWT through the DCR proxy. Subsequent MCP calls reuse the cached JWT until it expires; the refresh token renews it automatically.

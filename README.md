# Aashish Mahato

I build trustworthy, local-first infrastructure for AI agents.

My work sits at the intersection of AI systems, developer tooling, security, and observability. I care about software that is fast, inspectable, privacy-aware, and honest about what it measured.

## What I build

- **Agent security** — runtime permissions, approval workflows, sandboxing, and audit trails
- **Agent observability** — local-first usage, cost, provenance, and performance tracking
- **AI developer tools** — coding agents, verification workflows, MCP integrations, and CLIs
- **Decision systems** — fast structured inference instead of unnecessary token generation

## Featured projects

| Project | What it does |
| --- | --- |
| [agentvault](https://github.com/aashish254/agentvault) | Runtime permission firewall for AI agents with approvals and tamper-evident audit logs |
| [burn](https://github.com/aashish254/burn) | Local-first cost and usage ledger for Claude Code, OpenCode, Codex, and Gemini CLI |
| [limen](https://github.com/aashish254/limen) | Opt-in local proxy that measures and inspects what coding agents resend |
| [flash-coder](https://github.com/aashish254/flash-coder) | Agentic coding CLI with oracle-scored patches and mutation-tested verification |
| [myna](https://github.com/aashish254/myna) | Typed decision engine for choice, score, and yes/no decisions in one forward pass |
| [ulp](https://github.com/aashish254/ulp) | Privacy-first protocol for portable AI coding usage and cost records |

## Open-source work

A large part of my open-source work is upstream contribution rather than maintaining isolated forks. Counts below verified December 31, 2026. These bullets highlight selected repositories: they total 394 merged pull requests, while the 401 link under Elsewhere is the full external total.

- **[Laya](https://github.com/NandhaKishorM/laya)** (322 merged PRs, 516 commits on `main`): batching, TypeScript SDK, CLI workflows, MCP tools, routing, long-document inference, hooks, and benchmark infrastructure. Selected merged fixes: [#516 schema-driven MCP decision tool](https://github.com/NandhaKishorM/laya/pull/516), [#456 confidence-based abstention gating](https://github.com/NandhaKishorM/laya/pull/456), [#1402 reject non-map SHA-256 pins in the TS SDK](https://github.com/NandhaKishorM/laya/pull/1402), [#1519 translate choice labels back to caller labels](https://github.com/NandhaKishorM/laya/pull/1519). [All merged PRs on Laya](https://github.com/NandhaKishorM/laya/pulls?q=is%3Apr+is%3Amerged+author%3Aaashish254). Also 1 merged PR in [vegaml](https://github.com/NandhaKishorM/vegaml) fixing CLI question parsing.
- **Meta** — [astryx](https://github.com/meta/astryx) (13), [lexical](https://github.com/meta/lexical) (3), [jscodeshift](https://github.com/meta/jscodeshift) (1), [prophet](https://github.com/meta/prophet) (1): time parsing and clamping, color parsing, accessibility and keyboard reachability, module-path resolution, JSX attribute matching, and init-dict validation. Also [time](https://github.com/meta/time), where 2 PRs were imported and landed upstream with credit: [#587](https://github.com/meta/time/pull/587) landed as [d9ed9ea](https://github.com/meta/time/commit/d9ed9ea949818a2782f54afcac523e32580e016f) (PathTrace identity parsing exact to the length field) and [#588](https://github.com/meta/time/pull/588) landed as [beb208d](https://github.com/meta/time/commit/beb208d3be0c760558e8b0a19a129163a293558e) (RTCM 1033 descriptor length validation and preflight). These landed commits are separate from the 18 GitHub-merged Meta PRs above and the 401 total.
- **Apple** — [swift-collections](https://github.com/apple/swift-collections) (7), [pkl](https://github.com/apple/pkl) (2): collection range and bounds correctness, batch-insertion termination, stale-bit fixes, and `hashCode`/`toString` edge cases around negative zero and overflow.
- **Microsoft** — [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) (3), [ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) (2), [ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) (2), [AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) (1), [Web-Dev-For-Beginners](https://github.com/microsoft/Web-Dev-For-Beginners) (1): prompt sanitization, URL and request validation, MCP stream-resumption persistence, and course-link repairs.
- **freeCodeCamp** — [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) (8): curriculum hint and assertion alignment across Python and coding challenges.
- **MDN** — [content](https://github.com/mdn/content) (3), [browser-compat-data](https://github.com/mdn/browser-compat-data) (1): code-example API-name corrections and Safari `sizes="auto"` compatibility data.
- **public-apis** — [public-apis](https://github.com/public-apis/public-apis) (5): dead-link removal, broken table repair, auth/HTTPS vocabulary normalization, and description length bounds.
- **Agent tooling** — [orca](https://github.com/stablyai/orca) (3), [odysseus](https://github.com/odysseus-dev/odysseus) (3), [mempalace](https://github.com/MemPalace/mempalace) (2), [openclaw](https://github.com/openclaw/openclaw) (1), [openworker](https://github.com/andrewyng/openworker) (1), [paperclip](https://github.com/paperclipai/paperclip) (1), [headroom](https://github.com/headroomlabs-ai/headroom) (1), [archify](https://github.com/tt-a1i/archify) (1): terminal and PATH recovery, packaged-launch preflight, memory-ID validation, duplicate-triple deduplication, file-truncation guards, `KeyError` handling for unlisted model IDs, reporting fixes, and geometry rounding.
- **Other contributions** — [youtube](https://github.com/code-charity/youtube) (1): optional OPUS audio codec blocking; [ProtocolCanary-Fixtures](https://github.com/StellarCanary/ProtocolCanary-Fixtures) (1): recursive fixture discovery test coverage; [covjson-msgspec](https://github.com/chuckwondo/covjson-msgspec) (1): self-documenting test assertions; [awesome-agent-runtime-security](https://github.com/bureado/awesome-agent-runtime-security) (1): AgentVault listed under sandboxing and isolation; [flake8-bugbear](https://github.com/PyCQA/flake8-bugbear) (1): B020 false-positive fix.

## Engineering principles

- Local-first by default
- No telemetry unless explicitly enabled
- Security boundaries should be testable
- Benchmarks should be reproducible
- Failures should explain themselves
- Fixes belong upstream

## Elsewhere

- [Website](https://www.aashishkumarmahato.com.np/)
- [Open-source breakdown](https://www.aashishkumarmahato.com.np/open-source)
- [LinkedIn](https://www.linkedin.com/in/aashish-mahato-572611257)
- [LeetCode](https://leetcode.com/u/aashish124/)
- [401 merged pull requests across external GitHub organizations and repositories](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aaashish254+-user%3Aaashish254) (verified December 31, 2026)
- [All pull requests](https://github.com/pulls?q=is%3Apr+author%3Aaashish254)

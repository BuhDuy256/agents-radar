# Tech Community AI Digest 2026-12-04

> Sources: [Dev.to](https://dev.to/) + [Lobste.rs](https://lobste.rs/) | 5 items | Generated: 2026-12-04 00:59 UTC

---

## Workflows
### Giving an agent the government's tax calculator instead of model memory
The author wired Brazil's official Receita Federal reform calculator into an MCP server so an agent computes CBS, IBS and IS with the government's engine rather than recalled rates. The server wraps the Java API in Python and exposes 11 tools, including `calcular_tributos`, `consultar_ncm` and `explicar_erro`; agents pick what to ask, the API decides the math. One detail the author highlights: the API returns HTTP 200 even when an item fails, so callers must read `estadoItem` per item. A test checks the education item produces exactly R$ 42.24 of CBS. Limits: reference rates exist only for 2026, Simples Nacional and DANFSe are not covered, and the project is not affiliated with Receita Federal.
Source: [dev.to](https://dev.to/marlonferreira1800hue/how-i-stopped-an-ai-from-guessing-tax-math-calling-brazils-official-calculator-through-an-mcp-16am)
Engagement: 4 reactions · 2 comments · 4 min read

## Experiments and comparisons
### Stale memory note did not fool Claude; the code won 30 times
The author tested whether a stale project note ("strip leading zeros") would make Claude apply an outdated rule after a later commit changed it. Three groups ran ten times each: no memory, the stale note as a normal hit, and the stale note with a one-line warning that its files changed. All thirty runs were correct under a pre-registered stop rule. In the small repo Claude printed every file and the last two commits; in the enlarged 180-file repo it searched, opening the named file instead. The author notes the trap had a weakness: the new rule lived under the exact term searched. The warning shipped anyway, and would apply to 488 of 1,377 lessons with file paths.
Source: [dev.to](https://dev.to/heinrichneb/i-tried-to-trap-my-ai-with-a-stale-memory-it-read-the-code-instead-e42)
Engagement: 7 reactions · 6 comments · 7 min read

### Token counts for 11 agent-browser setups ranged from 30k to 2.5M
The author ran the same three browser tasks through eleven methods and counted tokens entering the context, using Claude's public tokenizer and the official screenshot formula. On the 22-field two-page form, screenshots re-read 2,480,688 tokens across 54 calls; Playwright MCP 318,910; Playwright CLI 92,872; Colibri's `browse_task` mode 29,750. The author states the main drivers: number of turns, full snapshots after page changes, and error retries. Disclosure: Colibri is the author's own MCP server and the test pages are the author's, so the results favor it; agents were simulated, not real models, and CLI tools were chained into single shell calls.
Source: [dev.to](https://dev.to/t4zxxx1/i-measured-11-ways-to-give-an-ai-agent-a-browser-the-token-bill-ranged-from-30k-to-25m-409l)
Engagement: 4 reactions · 4 comments · 5 min read

### A controlled protocol for testing whether better tool descriptions change selection
The author published a runnable evaluation that changes only top-level tool descriptions while holding names, argument schemas, ordering and behavior constant, to check whether longer descriptions improve an agent's tool selection. It targets three event-workflow tools and eight requests with explicit expected calls, runs each arm three times per case, and includes contract tests that strip descriptions to confirm nothing else differs. Results are not reported — the result fields are empty, and browser and provider runs are marked as not run. The author argues eight authored cases are a small sample, unexpected writes deserve separate attention from wrong reads, and reports should include pinned package version, model identifier and raw reports.
Source: [dev.to](https://dev.to/gde/do-better-webmcp-descriptions-improve-tool-selection-build-a-controlled-evaluation-10ai)
Engagement: 17 reactions · 11 comments · 4 min read

### MCP handles discovery, not authorization, and the demo hides the gap
The author argues interoperability is not authorization: a tool schema can say "Admins only" without enforcing anything. Four illustrative scenarios show the gap — the server authenticates a service account rather than the user, the model fills in `tenant_id` from conversation or a prompt injection, one broadly scoped token backs every tool, and approval is just a chat message. The author points to the MCP specification, which makes authorization optional, requires servers to validate tool inputs and access controls, and tells clients to treat annotations as untrusted. The suggested enforcement checks scopes, tenant and policy server-side from a verified session, keeps credentials narrow, and requires approval the model cannot grant itself.
Source: [dev.to](https://dev.to/cyclopt_dimitrisk/mcp-didnt-give-your-agent-permission-it-gave-it-a-phone-book-41hp)
Engagement: 16 reactions · 4 comments · 3 min read

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*
# Hacker News AI Community Digest 2026-12-04

> Source: [Hacker News](https://news.ycombinator.com/) | 8 stories | Generated: 2026-12-04 00:59 UTC

---

### MiniMax releases open-weight M4 model with 2.74T parameters and 1M-token context
MiniMax announced MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74T total parameters, 66B active per token, and a 1M-token context window. The company says the weights will be released soon. It uses MiniMax Sparse Attention 2 and MFlashKV to offload runtime KV caches to SSDs, and a scale-out-then-scale-in RL strategy with multi-teacher on-policy distillation. MiniMax claims M4 shows competitive results on long-horizon coding and agentic tasks, and higher throughput than many smaller open-weight models on Ascend 950DT hardware. The material does not give benchmark tables.
Source: [github.com](https://github.com/MiniMax-AI/MiniMax-M4) · [HN](https://news.ycombinator.com/item?id=50747624)
395 points · 144 comments

### DeepMind agent teams cut quantum circuit costs, verified with Lean
Google DeepMind used teams of Gemini 4 agents to improve known quantum algorithms, then proved each result with the Lean theorem prover. The reported results include an 11.8× cost cut for an inertial confinement fusion calculation, an 8× cheaper simulation for a light-sensitive molecule, and a 2.5× improvement for Cytochrome P450, with memory dropping from 481 to 333 qubits. The teams also report a 2.57× speedup for a Grover's algorithm implementation and 290× for arcsin. DeepMind open-sourced its Lean library, problem specifications, and verified solutions. The limitation: these circuits still need more resources than early error-corrected quantum computers are likely to provide.
Source: [deepmind.google](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) · [HN](https://news.ycombinator.com/item?id=50731215)
139 points · 24 comments

### ext harness lets agents write execution policies, verified before loading
Researchers at UT Austin introduced ext, an agent harness inspired by eBPF. Agents write execution policies through typed hooks in a restricted language, and an SMT verifier using Z3 proves each policy satisfies built-in and operator rules before it loads. The harness owns mechanisms and enforces invariants. In early tests, ext reported zero rule violations across over 550 runs, held a $0.30 budget in all six runs of a 1.2M-token incident-log QA task, and scored 199/204 and 204/204 on a 200K-window incident audit where vanilla Sonnet 4.6 aborted both runs. The authors say ext is under active development and code will be released soon.
Source: [ut-infraai.github.io](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) · [HN](https://news.ycombinator.com/item?id=50740535)
282 points · 82 comments

### Black Forest Labs launches FLUX 3.1 Image with 3-second generation
Black Forest Labs announced FLUX 3.1 Image, which the company says generates and edits images in 3 seconds and scores above Nano Banana 2.1 in third-party Elo rankings. It supports mask-based editing, hex-code color specification, bounding boxes, multi-reference consistency, and output up to 16 MP in under 15 seconds. Two modes are priced at $0.015 per 1 MP image for fast and $0.030 for quality, input images included. The company says companies can license the weights and fine-tune them on their own data. It is available in Image Studio and through the BFL API.
Source: [bfl.ai](https://bfl.ai/blog/flux-3-1) · [HN](https://news.ycombinator.com/item?id=50750293)
96 points · 25 comments

### Truss prototype targets formally verified, agent-written software
Bret Taylor published Truss, a prototype language whose atomic unit is a contract specifying data structures, functions, and formally verified behaviors. Providers implement contracts and ship a proof of conformance, so clients rely on contract claims instead of re-verifying each provider. The compiler generates a correctness proof and uses supplied evidence to validate bindings. The standard library includes examples for sort, SHA-256, HTTP response framing, ZIP extraction, JSON strings, CRC-32, and byte buffers. The author states Truss is only a prototype and frames it as a conversation starter about platforms for agent-written software, not a finished language.
Source: [github.com](https://github.com/finiteloop/truss) · [HN](https://news.ycombinator.com/item?id=50733838)
129 points · 100 comments

### Dwarkesh Patel proposes 90-day public deployment before RSI use
Dwarkesh Patel proposed an amendment to Dario Amodei's pacing essay: a model must be publicly deployed for at least 90 days before it can be used to build a successor. He argues that if a model is too dangerous to release, it is more dangerous to use for recursive self-improvement inside a data center. He also predicts the capability gap between internal and external models will grow, citing leaked estimates that roughly a third of Claude usage is Anthropic's own and over 70% of its compute goes to training, experiments, or internal use. The essay does not present evidence that labs have adopted the policy.
Source: [dwarkesh.com](https://www.dwarkesh.com/p/no-internal-external-gap) · [HN](https://news.ycombinator.com/item?id=50735572)
852 points · 554 comments

### Goldman Sachs report flags early signs of AI affecting US jobs
Goldman Sachs is seeing the first signs of AI taking American jobs, according to a Yahoo Finance report. The article content could not be retrieved, so no figures, sectors, or time period can be confirmed from the material.
Source: [finance.yahoo.com](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html) · [HN](https://news.ycombinator.com/item?id=50749819)
103 points · 88 comments

Full article content could not be retrieved.

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*
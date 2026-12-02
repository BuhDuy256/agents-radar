# Hacker News AI Community Digest 2026-12-03

> Source: [Hacker News](https://news.ycombinator.com/) | 8 stories | Generated: 2026-12-02 21:34 UTC

---

### The Bitter Lesson Ate Your AI Factory
Stanislav Zmiev argues that every AI workflow gets killed by the next, smarter model, because any harness or set of rules you add on top will be outshone by a larger model. He cites his own observation of DeepSWE runs where a near-bare mini-swe-agent did as well as or better than Claude Code and Codex CLI, and claims that a plain Opus 5.5 prompt now outperforms elaborate factories. He says the advice applies only to those using frontier models — in the Qwen world these workflows remain valid — and suggests ignoring most AI courses and books in favor of lab model-release notes.
Source: [zmievsa.org](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) · [HN](https://news.ycombinator.com/item?id=50727922)
325 points · 261 comments

### Claude's 5-Minute Prompt Cache Costs 23% of a Coding Bill
Across 30 days of coding-agent traffic from October 24 to November 22, 2026, 23.1% of the Claude bill went to rebuilding prompt caches that expired during developer breaks, versus 9.3% on GPT models, according to Requesty. The gap sits entirely in pauses of 5 to 30 minutes: Claude lost 15.2% there while GPT lost 0.8%, because Claude's default cache TTL is 5 minutes and GPT-6.1 Sol's is 30 minutes. On breaks longer than 30 minutes both families lose roughly the same share. The company says most coding tools never opt into Claude's 1-hour cache option, which costs 2.0x writes instead of 1.25x.
Source: [requesty.ai](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · [HN](https://news.ycombinator.com/item?id=50717029)
453 points · 201 comments

### AI Code Illustrations Beat Dedicated Image Models for Editable Design
Simon Willison writes that frontier text models released in the second half of 2026 are now better at visual design than their predecessors, and that code-driven images are more useful than bitmap output for diagrams, posters, UI and game assets. He tried Gemini 4 Neon in AI Studio to produce an SVG poster on the Kakapo recovery project, iterating with follow-up prompts after checking facts with Google searches. The result stays fully editable in Inkscape or any editor, unlike image-model output where you cannot grab one layer and change it directly. He still recommends dedicated image models for photorealistic work.
Source: [simonwillison.net](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) · [HN](https://news.ycombinator.com/item?id=50724017)
441 points · 195 comments

### GameMaker Adopts Godot's AI Contribution Rules
GameMaker announced it is formally adopting the Godot Engine project's AI contribution guidelines, citing consistency across the game development industry. The rules require contributors to review and understand their own submissions, forbid AI agents submitting PRs on a contributor's behalf, and treat changes of 15 lines or less as trivial while larger changes are assessed individually. The company says it will not remove editors or force AI workflows on users, and that human eyes must be on all architecture, planning, bug fixes and approval.
Source: [gamemaker.io](https://gamemaker.io/en/blog/gamemaker-ai-contributions) · [HN](https://news.ycombinator.com/item?id=50729675)
181 points · 176 comments

### Draftmux Edits Agent-Written Text Beside a Live Preview
Draftmux is a macOS, Linux and Windows app for polishing messages an agent writes — PR descriptions, issues and Slack updates — in an editor rather than the agent's chat window. A `/draftmux` command forks the session so the fork writes the first draft from context already discussed; you then edit Markdown next to a preview rendered as GitHub, Slack, rich text or plain text. Selecting text offers Shorten or Tighten alternatives, and a chat message changes just that selection. Copy is formatted for the target with ⌘⇧C, and `draftmux README.md` opens any file as a draft with its own agent session.
Source: [draftmux.raine.dev](https://draftmux.raine.dev/) · [HN](https://news.ycombinator.com/item?id=50713581)
224 points · 100 comments

### Anil Madhavapeddy Suggests Medium-Term AI 'Prepping': Own Your Identity and Feeds
Anil Madhavapeddy responds to current AI-shutdown warnings by suggesting preparation for the medium term, on the assumption that power and infrastructure keep working. He suggests having agency over your own digital identity — most people's is their email, and a provider suspension can be as damaging as a compromise — and points to privacy-focused providers such as Fastmail or running your own mail server. Separately, he says he uses RSS and Atom feeds to choose what he reads before turning to algorithmic feeds, citing research that brief exposure to COVID-19 news reduced positive affect while kind-act exposure did not.
Source: [anil.recoil.org](https://anil.recoil.org/notes/ai-prepping) · [HN](https://news.ycombinator.com/item?id=50730923)
139 points · 168 comments

### AI Adoption Fails as a Mandate, Succeeds as an Org Design Problem
Kevin Mannix argues that most AI adoption failures come from top-down mandates that clash with existing structures, citing reporting on Proton's CEO calling an employee's AI skepticism "bullshit and loser thinking." He says the cloud migration offers a better model: the shift moved responsibilities from centralized IT into development teams and created new platform and DevEx functions. Only the timing differed — Netflix took from 2008 to 2016, Capital One finished in 2020 after eight years. He says removing AI's specific powers reduces rollout to a classic org design problem.
Source: [cottageindustry.ai](https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem) · [HN](https://news.ycombinator.com/item?id=50733215)
62 points · 35 comments

### Anthropic Suspended a Developer in the Busiest Week of the Year
A developer writes that Anthropic suspended them during their busiest week of the year. No details on the cause, duration or appeal outcome are available from the title alone.
Source: [weli.dev](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · [HN](https://news.ycombinator.com/item?id=50716345)
Full article content could not be retrieved.
496 points · 363 comments

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*
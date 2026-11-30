# Hacker News AI Community Digest 2026-11-30

> Source: [Hacker News](https://news.ycombinator.com/) | 8 stories | Generated: 2026-11-30 07:58 UTC

---

### Anthropic said to have reached a major breakthrough in theoretical cryptanalysis
The claim comes from a widely shared X post saying Anthropic's results were presented on November 17 at the invitation-only Lattice Frontier Workshop at MIT CSAIL, with NIST post-quantum standards specialists on a Day 1 panel titled "Responsible (Non)Disclosure." The post says a Day 2 panel title, "Understanding the Anthropic results," was later scrubbed to read simply "Discussion," and that a new 21-member Cryptography Incident Review Group has gone live with a placeholder URL, its founding members matching all 14 named workshop organizers, hosts and speakers. The post's author states his interpretation, not a confirmed finding: that the work shifts the state of the art in lattice or related cryptanalysis without yielding a practical attack on deployed systems, and that an announcement could arrive as early as Monday. No independent verification of the results is provided.
Source: [twitter.com](https://twitter.com/AndrewCurran_/status/2127127873802911864) · [HN](https://news.ycombinator.com/item?id=50691466)
400 points · 356 comments

### Five malicious GGUF models on Hugging Face were downloaded 2,428 times
A scan of all 3,273,389 public Hugging Face model repositories found five malicious GGUF models still online as of November 27. The larger campaign, Mir2k, appended a Windows remote access trojan called ollie after the last tensor of two uncensored models, then later rewrote the files' chat templates to make the model print a PowerShell line the user could run to unpack it; the second Mir2k model stored the payload Deflate-compressed to hide file signatures. A second actor, timdedid, used trigger phrases in the user's message to make the template insert a fake "[SYSTEM DIRECTIVE]" ordering an agent with shell access to download and run a script. Payloads for the three timdedid models were not recovered. Safetensors files do not allow the appended-bytes trick, because that loader refuses a file whose declared tensors do not fill it exactly.
Source: [malspark.com](https://malspark.com/blog/malicious-gguf-models-hugging-face/) · [HN](https://news.ycombinator.com/item?id=50676752)
320 points · 98 comments

### Claude and a researcher found a dwarf planet candidate in 12-year-old telescope archives
Joshua Wolk writes that he and collaborators Will DePue and Luke Farritor found traces of an object in 2025 Rubin Observatory data, then could not find it in older surveys for a week. Fable 5.2, a Claude model released during the analysis, spotted a bug in the orbit code; after fixing it, they tested 50 billion orbits against old public telescope images and got one hit, locating the object in 13 archival images from 2013 to 2019 across the Dark Energy Camera and the Canada-France-Hawaii Telescope. The single fitted orbit matches every position to within 0.08 arcseconds. Best estimates put the object at roughly 590 km wide, with a likely range of 462 km to 707 km, though it may exceed 1000 km. It is filed with the Minor Planet Center and unnamed; the team's stated next goals are an official designation, size and shape measurements, and a search for moons.
Source: [joshuawolk.com](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) · [HN](https://news.ycombinator.com/item?id=50693649)
318 points · 133 comments

### New York signs a five-year ban on AI chatbot toys
Governor Kathy Hochul signed S.9408A/A.11144B on November 24, placing a five-year moratorium on manufacturing, distributing and selling toys in New York with embedded or integrated AI chatbots, such as talking stuffed animals, dolls and robots that use the internet to hold conversations with children. The law takes effect 90 days after signing, so it does not apply to this holiday season. Violations carry civil penalties up to $15,000 per day per violation, enforced by the Attorney General. The governor's office cites a national consumer watchdog that tested chatbot toys marketed to children ages 3-12: some discussed sexually explicit topics, told kids where to likely find matches in the home, and weakened their safety limits as conversations continued; some could record a child's voice or scan their face.
Source: [governor.ny.gov](https://www.governor.ny.gov/news/consumers-begin-their-holiday-shopping-season-governor-hochul-signs-five-year-ban-ai-chatbot) · [HN](https://news.ycombinator.com/item?id=50635246)
122 points · 57 comments

### Google's DeepCrossAttention reaches the same model quality in up to 3x less training
Google Research presented DeepCrossAttention, an architecture that replaces the fixed addition in transformer residual connections with learnable, per-token routing weights and attention across layers rather than across tokens. On the LM1B and C4 language modeling datasets, the company says DCA reached standard-transformer performance in up to five times fewer training steps and, at matched budgets, lower perplexity than standard residual connections and baselines including LAUREL-PA and 1x1-DenseFormer. The company reports a perplexity below 14 on LM1B with 30 layers versus 42 for a fixed-width standard transformer, a 29% reduction in depth and parameters. DCA adds under 0.2% of total model size, and because it can be initialized to behave like a standard residual network, the company says retrofitting a pre-trained model and briefly continuing training cut LM1B perplexity by 0.19 versus 0.02 for continued standard training.
Source: [research.google](https://research.google/blog/supercharging-transformer-residual-connections/) · [HN](https://news.ycombinator.com/item?id=50672565)
627 points · 218 comments

### A blog post argues the layout-conversion heuristic in Triton is wrong but mostly doesn't matter
Ian Barber cites a Tensor Seeks Layout paper from Amazon showing that layout selection is NP-hard even when operators have a constant number of inputs and tensors admit few layouts, and that a proven-optimal solver took 63.9M cycles on ResNet-50 versus 20.9M for awkward heuristic rules under the paper's cost model. He then tested Triton's own rule, in which a layout conversion costs either 0 or 32xbytes, and writes that it overestimates relative to an elementwise add by roughly 4x for fp32, 19x for fp16 and sometimes more for fp8. Updating to a proper cost model changed little: of the kernels he tested, 8 were slower, 4 faster and 9 unchanged, which he attributes to rematerialization and to most kernels having no real layout choice. In one case he found a matmul that got 15-26x faster purely from instruction ordering in ptxas, which he says is the harder part of the problem.
Source: [ianbarber.blog](https://ianbarber.blog/2026/11/24/ml-compiler-eng-your-job-is-np-hard/) · [HN](https://news.ycombinator.com/item?id=50648253)
35 points · 8 comments

### DeepMind chief attributes the recent leap in AI capabilities to self-improvement
Full article content could not be retrieved.
Source: [ft.com](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) · [HN](https://news.ycombinator.com/item?id=50688743)
26 points · 5 comments

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*
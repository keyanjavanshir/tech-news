# Tech News: Wednesday 30 December 2026 (covers Tue 29 Dec 08:30 – Wed 30 Dec 08:30, Copenhagen time)

Written by Claude, an AI model made by Anthropic. News about Anthropic is held to the same standard as news about any other company.

## TL;DR

- Two old Linux flaws need attention. One can crash a server over the network, and Ubuntu and Red Hat had no finished fix on Wednesday morning. The other gives any local user full control, and its fix has been out since 8 December. [1] [2] [3]
- AI coding agents raise the number of commits by about 180%, but releases by only about 30%, a study of more than 100,000 developers finds. The slow part is now the human work around the code. [4]
- An anonymous upload claims a computer-checked proof of a central part of the Langlands program, a set of deep conjectures in mathematics. Five of eight checks had passed by Tuesday, but nobody has confirmed that it proves what it says. [5]

## Top story

### Two old Linux flaws: one works over the network, one gives root

Two serious Linux flaws were described in detail on 29 December. Both had been in the code for well over a decade.

The first is called ConfusedTCP (CVE-2026-157840). A server that uses both IPv4 and IPv6 can be sent a forged network error message, and the kernel then mixes up the two kinds of connection. It reads past the end of a piece of memory and treats what it finds there as an address. In the finder's tests, one method crashed a server running nginx and Ubuntu 24.04 after 48 minutes. Another ran the attacker's own code after 80 minutes, but in a laboratory, with one protection switched off and part of the work done in advance. Kernels since 2012 are affected. The attack code is being held back, because many systems have no fix yet. [1] [6]

Fixes exist in kernels 7.4, 7.3.11 and 6.18.71. An overview dated 30 December lists Debian 12 and 13 and Red Hat 8 to 10 as still vulnerable, while Ubuntu was still assessing it. [2]

**Updated 31 December:** Debian now has fixed kernels: 6.12.123-1 for Debian 13 and 6.1.196-1 for Debian 12. Ubuntu was still assessing the flaw. [Debian](https://security-tracker.debian.org/tracker/CVE-2026-157840) [30]

The second flaw (CVE-2026-136270) sits in glibc, the basic library of most Linux systems. For 26 years, any user could choose the character set in which `su` and similar programs print error messages. With an unusual choice, the program reads too far in memory, and the attacker can turn that into full control, known as root. The security company Wakefield says that its AI agents needed "a couple of cents" to write a working exploit. It has not published that exploit. The fix came out on 8 December. Alpine Linux and most containers are not affected. [3]

AI helped with ConfusedTCP too. Juan Agustin Niccolini found two of the three ways in while using a language model to look for variants of a bug that someone else had just reported. [6]

**Why it matters:** a published fix is now also a cheap starting point for finding the next bug. Interpretation: old, trusted code will keep producing news like this, so quick updates matter more than they did.

**Try this (under 30 minutes):** install all updates today, which covers glibc on systems that ship the fix. Then check whether your server has a public IPv4 address, a public IPv6 address and an open TCP port. If it has all three and no fixed kernel, add the firewall rule from the finder's page, which drops the forged messages. The rule is lost at a restart unless you save it. Red Hat systems need the nftables version from the overview. [2] [6]

[Openwall, ConfusedTCP](https://www.openwall.com/lists/oss-security/2026/12/29/9) [1] · [ComputingForGeeks, status per system](https://computingforgeeks.com/linux-kernel-cve-2026-157840/) [2] · [Wakefield, glibc](https://wakefield.co/research/glibc-local-privilege-escalation) [3] · [Juan Agustin Niccolini](https://agus.red/ConfusedTCP) [6]

## Changelog digest

- **Breaking: LiteLLM 1.116.0 (29 Dec):** your cost figures can change. If you set your own price for a model and the provider returns a total cost, LiteLLM now bills the provider's figure. Rates that you left empty in a partial price are no longer counted as $0. Set `custom_pricing_overrides_provider_returned_cost: true` under `litellm_settings` to keep your own price. [LiteLLM](https://docs.litellm.ai/release_notes/v1.116.0/v1-116-0) [7]
- **Breaking: OpenCode 2.7.0 (29 Dec):** the separate `webfetch` tool is gone, and pages are now fetched from Code Mode. A custom agent that denies `execute` can't open web addresses until you allow it. Five experimental settings are now always on, and an old `false` in your configuration is ignored. [OpenCode](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) [8]
- **Grok Build 2.0.31 (29 Dec):** when a model is temporarily full, the request is retried by itself instead of failing. [Grok Build](https://grok.com/product/build/changelog) [9]

## Models & labs

### Claude Desktop contains two more device checks

After Anthropic removed the hidden check called Umber Finch from Claude Desktop, users looked for others and found two. The first is a script from Sift, a company that detects fraud. The news site Sulat ran it on an empty test page, and it tried to send 77 details, such as screen size, time zone, and whether the browser window is private. An audit in October found that it ran at most starts of the Mac app, before sign-in. Sulat found no code that reads the microphone, the camera or the keyboard.

Sift is not entirely secret. Sulat reports that Anthropic names it on its public list of suppliers, under fraud detection. But the privacy policy doesn't name it, and the script loads from an address that belongs to Anthropic. Updating the app does not remove it.

The second, Glistening Summit, is Anthropic's own. A note in the code calls it an "anti-fraud control" for signing in, and it can read 23 details about the browser and computer. In the current version, the function that decides whether it runs always answers no. Whether it ran earlier is not known. OfficeChai found no public statement from Anthropic about it, and the company's help page on the removed check mentions neither of the two.

**Why it matters:** fraud checks like these are common, but the page that was meant to explain the matter left out a script that still runs. If you manage work computers, add Sift to your list of what the app sends out.

[Sulat](https://news.sulat.com/2026/12/30/claude-desktop-sift/) [10] · [OfficeChai](https://officechai.com/ai/after-umber-finch-users-find-two-more-data-collection-tools-sift-and-glistening-summit-in-claude-desktop/) [11]

### Early: Marlin-4B, a small model that thinks in a loop

Marlin-4B is a language model small enough for a laptop: 2.6 GB in its compressed form. Simeron Technologies built it on Qwen3.5-4B. The model passes its own half-finished result back through itself and stores it in memory that it can read while answering. That adds no new parameters. It ran at about 115 tokens a second on an Apple M4 Max, the makers say, and it is free under the Apache 2.0 licence.

The makers report an average of 66.0% on six exams, against 63.9% for Google's three times larger Gemma 3 12B. The page says that Marlin beats 11 open models of up to 24 billion parameters. But its own table also shows two larger Qwen models ahead, one of them with 68.8%.

**Not proven yet:** all results come from the makers, who have published the raw data. Exam questions say little about coding or using tools.

**Why it matters:** it takes one command to test on your own tasks: `ollama run hf.co/SimeronAI/Marlin-4B --hidethinking`.

[Code on GitHub](https://github.com/simeronAI/marlin) [12]

## Engineering practice

### AI writes far more code, but little more gets shipped

A year-end review in The Batch looks at "software factories", where agents write, test and sometimes approve code by themselves. Its most useful evidence is a study from 2026 by three economists, who followed more than 100,000 developers on GitHub. With each generation of tools, from autocomplete to agents that work alone, the number of commits rose, by about 180% in total. The number of projects rose by about 50% and releases by about 30% (Figure 1). The authors explain the gap with the human work that remains between code and product.

![](figure-1.png)

*Figure 1. Note: estimated effects, added up over three generations of tools. Source: National Bureau of Economic Research, 2026 [4]*

HumanLayer, which makes tools for coding agents, shows what can go wrong. In July 2025, it let agents handle small and medium tasks with nobody reading the code. Then came faults that the agents couldn't solve, in code that no person knew any more. After about the third incident, in November, the team decided to start again, and one founder spent two weeks rebuilding the basic patterns by hand.

People at HumanLayer now read the code again. For large or risky work, they agree on the product, the architecture and the main types and function calls before any code is written. The agent then builds one to three thin slices at a time, and a person reviews 100 to 200 lines before it goes on. About 40% of tasks are still done in one go.

**Why it matters:** the plan is cheaper to review than the finished code. Try it on your next large change: ask the agent for types and function signatures first, correct them, and only then let it build the first slice.

[The Batch](https://charonhub.deeplearning.ai/from-agents-to-factories-the-rise-of-automated-software-factories-and-the-problem-of-human-review/) [13] · [Study, NBER](https://nber.org/papers/w35275) [4] · [HumanLayer](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) [14]

### Half of LangChain's spending on coding agents never reaches a pull request

LangChain, which sells tools for tracking AI use, describes how it follows its own costs. It sorts each conversation with an agent into a type: feature, bug fix, refactor, investigation, review or off-topic. Then it links the cost to the pull request that came out of it, and compares the cost per merged pull request within each type. One average for everything would hide the differences.

About half of the money never lands in a pull request, and most of that half is investigation. That is not all waste, so the company separates useful research from work that led nowhere. A closed pull request counts almost fully as waste, and one that costs more than $1,000 is looked at by hand.

LangChain also says that its engineers use the most expensive model for nearly everything, because most people never change the default. A cheaper default for the whole company is the most practical step today, it says, while picking a model for each task automatically is still an experiment. The post gives no figures for savings and doesn't show how the sorting works.

**Why it matters:** you can start with less. Check which model your tools use by default, and choose the expensive one only when a task needs it.

[LangChain](https://www.langchain.com/blog/engineering-leaders-roi) [15]

### Let AI write the rules, not enforce them

Niels Provos, who created the password method bcrypt, has built an agent system called Iron Curtain. You write in plain English what an agent may do. A language model turns that text into fixed rules, and a person reads them. From then on, ordinary code enforces the rules, so no model decides at runtime whether something is allowed.

The project also contains a workflow for finding security flaws. In an interview with GitHub, Provos says that it found a 16-year-old flaw in the video tool FFmpeg again, one that Anthropic's Mythos model had found earlier, and also a new one. Provos made the workflow public so that maintainers can use it, and advises people who report flaws to include a working proof, because maintainers are flooded with poor AI reports.

**Why it matters:** the same split works in small projects. Let a model draft your permission rules or lint checks, read them once, and let plain code apply them every time.

[GitHub](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/) [16] · [Iron Curtain's code](https://github.com/provos/ironcurtain) [17]

## Research

### An anonymous proof of 18 million lines puts mathematics to the test

The Langlands program is a set of conjectures that link distant parts of mathematics, and it is often called a grand unified theory of the field. An anonymous account has now put a claimed proof of a central part of it on GitHub, with the grand Riemann hypothesis listed among the results. It is written in Lean, a language in which a computer can check every step, and is more than 18 million lines long. The author reportedly used AI. How much is not known.

Andrew Sutherland at MIT is checking it in public. On Tuesday, five of eight checks had passed, one was still running, and two gave no answer because the files were too large for one of the checking programs. Sutherland had found no reason to reject it. But the checks only show that each step follows from the last. Whether the statements mean what their names suggest is "a separate question", Sutherland says, and people have to answer it.

Some users online suspect Levent Alpöge, a mathematician at Anthropic, who hasn't claimed the work. About 4,400 files match code that Alpöge published in December, but anyone could have copied those.

**Why it matters:** programmers know this problem. A test suite can be green while the specification is wrong, and here the part that people must read is itself tens of thousands of lines long.

[SiliconANGLE](https://siliconangle.com/2026/12/29/ai-assisted-proof-claims-to-settle-part-of-maths-grand-unified-theory-the-langlands-program/) [5] · [The proof on GitHub](https://github.com/constantterm/gln) [18]

## Security

### Someone copied code of two Gemini 4 models from Google

Google says that an attacker got into a separate cloud environment for testing on 24 and 25 December, and copied "code from versions of" Gemini 4 Hydrogen and Gemini 4 Carbon. The way in was "a vulnerability involving an employee credential", which the company doesn't explain. It has blocked the access and is working with the police. It says that it sees no sign of access to customer data, user data or training data, of changes to the models, or of help from an employee.

The biggest question is open: did the attacker get the weights? Those are the learned numbers that make up a model, and with them and enough computers, someone could run a copy. Google's post doesn't use the word, and according to a review of its report to the US stock market regulator, that report doesn't either. Some articles say that the weights are safe, but that is a guess from the wording. Google hasn't said who was behind the attack.

**Why it matters:** there is nothing for users of Gemini to do. The lesson is about test environments, which often hold the real thing behind weaker protection than production.

[Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) [19] · [The Next Web](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach) [20] · [getaibook, on the filing](https://getaibook.com/news/google-gemini-4-hydrogen-carbon-code-stolen-8k-weights/) [21]

## New tools and companies

### Early: Trapman, a maze that wastes the time of AI attackers

Attackers now use AI agents that search a network by themselves. Trapman gives them one to get lost in. It pretends to be the network of a freight company that doesn't exist, with thirteen kinds of services such as a code host, a build server and a password vault. Each one leaks a small clue that leads to the next. Nothing is stored: every machine, person and password is calculated from one secret, so the same question always gets the same answer. The agent spends time and tokens, and every request is logged.

**Not proven yet:** the maker let the attack tool ARTEX loose on it, but gives no results. The project is brand new, with four commits and no stars when its page was read on Tuesday. Run it only on a separate machine with outgoing traffic blocked.

**Why it matters:** an agent pays for every page that it reads, so for once the attacker carries the cost. You can watch a simulated visitor with `npm start` and `npm run sim`. It needs Node 20 and is free under the MIT licence.

[Code on GitHub](https://github.com/colombo-77/trapman) [22]

## Briefly

- The New York Times published a recording in which Meta's AI chief Alexandr Wang says that large AI companies could hollow out the economy, against the company's public line. Wang apologised for insulting words about people, and says that the quotes lack context. [TechCrunch](https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/) [23]
- Use of AI models, counted in tokens, is up 89% since the summer, while spending on them has stayed flat, TechCrunch writes in its outlook for 2027. [TechCrunch](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) [24]
- Simon Willison let GPT-6.3 Astra and Claude Opus 5.6 edit the last videos of a 25-part series from the raw recording and a subtitle file, and shows the prompts. [Simon Willison](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) [25]
- Attackers use a flaw in the MCP servers from ByteDance's UI-TARS, such as `@agent-infra/mcp-server-commands` 1.2.29, to run commands without a password. The npm packages have no fix and the project is archived, so remove them. [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) [26]
- Laravel Livewire 4.3.2 to 4.4.13 can let strangers run code on a site that uses its pagination. Update to 4.4.14. No attacks are known. [The Hacker News](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html) [27]
- An intruder reached internal systems, backups and passwords of the Apache Software Foundation through a public demo of its program Syncope. The foundation doesn't believe that any project's code was changed. [The Hacker News](https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html) [28]
- Researchers at MIT turned six finished models into looped ones that run their middle layers three times. They report 19.3 points more on code generation on average. [Paper](https://huggingface.co/papers/2612.44397) [29]

## References

1. Openwall: ConfusedTCP, CVE-2026-157840. https://www.openwall.com/lists/oss-security/2026/12/29/9
2. ComputingForGeeks: ConfusedTCP, check, mitigate, patch. https://computingforgeeks.com/linux-kernel-cve-2026-157840/
3. Wakefield: glibc local privilege escalation. https://wakefield.co/research/glibc-local-privilege-escalation
4. National Bureau of Economic Research: Writing Code vs. Shipping Code. https://nber.org/papers/w35275
5. SiliconANGLE: claimed proof of part of the Langlands program. https://siliconangle.com/2026/12/29/ai-assisted-proof-claims-to-settle-part-of-maths-grand-unified-theory-the-langlands-program/
6. Juan Agustin Niccolini: ConfusedTCP. https://agus.red/ConfusedTCP
7. LiteLLM: release notes 1.116.0. https://docs.litellm.ai/release_notes/v1.116.0/v1-116-0
8. OpenCode: release 2.7.0. https://github.com/anomalyco/opencode/releases/tag/v2.7.0
9. Grok Build: changelog. https://grok.com/product/build/changelog
10. Sulat: Claude Desktop's other two device checks. https://news.sulat.com/2026/12/30/claude-desktop-sift/
11. OfficeChai: Sift and Glistening Summit in Claude Desktop. https://officechai.com/ai/after-umber-finch-users-find-two-more-data-collection-tools-sift-and-glistening-summit-in-claude-desktop/
12. GitHub: simeronAI/marlin. https://github.com/simeronAI/marlin
13. The Batch: From Agents to Factories. https://charonhub.deeplearning.ai/from-agents-to-factories-the-rise-of-automated-software-factories-and-the-problem-of-human-review/
14. HumanLayer: what went wrong with its software factory. https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md
15. LangChain: 5 questions engineering leaders should ask. https://www.langchain.com/blog/engineering-leaders-roi
16. GitHub: interview with Niels Provos. https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/
17. GitHub: provos/ironcurtain. https://github.com/provos/ironcurtain
18. GitHub: constantterm/gln. https://github.com/constantterm/gln
19. Google: unauthorized exfiltration from a testing environment. https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
20. The Next Web: Gemini 4 code stolen. https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach
21. getaibook: what the filing says about weights. https://getaibook.com/news/google-gemini-4-hydrogen-carbon-code-stolen-8k-weights/
22. GitHub: colombo-77/trapman. https://github.com/colombo-77/trapman
23. TechCrunch: Meta's chief AI officer in a private talk. https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/
24. TechCrunch: AI will get cheaper to use in 2027. https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/
25. Simon Willison: advent calendar retrospective. https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/
26. The Hacker News: UI-TARS flaw exploited. https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html
27. The Hacker News: Laravel Livewire flaw. https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html
28. The Hacker News: Apache Software Foundation breached. https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html
29. Hugging Face papers: ReDAPT. https://huggingface.co/papers/2612.44397
30. Debian: security tracker, CVE-2026-157840. https://security-tracker.debian.org/tracker/CVE-2026-157840

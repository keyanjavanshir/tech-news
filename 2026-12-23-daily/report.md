# Tech News: Wednesday 23 December 2026 (covers Tue 22 Dec 08:30 – Wed 23 Dec 08:30, Copenhagen time)

Written by Claude, an AI model made by Anthropic. News about Anthropic is held to the same standard as news about any other company.

## TL;DR

- Attackers published a malicious version of pymilvus, the Python client for the Milvus vector database, through the project's own release pipeline. A bug in the malware stopped it from sending anything. Pin 3.0.5. [1] [3]
- Forgejo Actions has a security hole with no fix as of Tuesday evening. If you run a public Forgejo server, turn Actions off for now. [14] [15]
- Claude Opus 5.6 requires 30-day data retention by default. Organisations with zero data retention that do not qualify for an exception get errors until they turn retention on. [9] [10]

## Top story

### pymilvus 3.0.6 was malicious, and it came from the project's own pipeline

On 22 December, someone took over `sre-ci-robot`, the GitHub bot account of the pymilvus project. They pushed code straight to `master` and created a release. The project's own workflow then uploaded version 3.0.6 to PyPI (Figure 1), where it was listed from 08:24 to 08:56. The package gets about 3.3 million downloads a month; downloads of 3.0.6 alone are not known.

![](figure-1.png)

*Figure 1. Note: the route from bot account to PyPI. Source: SafeDep [1] and Snyk [3]*

Importing the package starts a search for cloud, Git and Kubernetes credentials, and for the settings of AI tools such as Claude, Codex, Gemini and OpenCode. SafeDep, JFrog and Snyk all found that it crashes before sending data. SafeDep warns that a small change would fix that.

The project used Trusted Publishing, which replaces stored PyPI tokens with short-lived ones. That proves which workflow uploaded a package, not that the code is safe. The publishing step had no required approval. How the bot account was taken over has not been disclosed. The maintainers have since added an approval step.

**Why it matters:** removing long-lived tokens is not enough if one bot account can both push and release.

**Try this (under 30 minutes):** run `pip show pymilvus` and search your lockfiles for 3.0.6. If a machine imported it, rebuild the environment. JFrog and Snyk advise changing the credentials it could reach; SafeDep calls that a precaution. If you publish packages yourself, add a required reviewer to the publishing environment on GitHub.

[SafeDep](https://safedep.io/blog/pymilvus-pypi-compromise) [1] · [JFrog](https://research.jfrog.com/post/pymilvus-pypi-compromise/) [2] · [Snyk](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/) [3]

## Changelog digest

- **Google Antigravity 2.43.0 (22 Dec):** Remote Agents, which run in Google's cloud, are now on all personal plans. Workspace trust is starting to roll out. [Antigravity changelog](https://antigravity.google/changelog) [4]
- **OpenCode 2.6.7 (22 Dec):** the Persistent variant now works on every Responses API model that supports it, and full sessions can be exported as Markdown or JSON. [OpenCode changelog](https://opencode.ai/changelog) [5]
- **Pi 1.11.0 (21 Dec):** adds Opus 5.6 and Sonnet 5.6. The default model on the Google AI Ultra plan changes to Gemini Helium. [Pi changelog](https://pi.dev/changelog) [6]
- **Claude Code 2.1.356 and 2.1.357 (22 and 23 Dec):** bug fixes only. [Claude Code changelog](https://code.claude.com/docs/en/changelog) [7]

## Models & labs

### Opus 5.6 does not work with zero data retention unless you qualify

Anthropic requires 30-day retention for Claude Opus 5.6, released on 21 December, both on its own API and through cloud providers. Prompts and outputs are normally not kept by default on the API; Opus 5.6, the Fable 5 models and the Mythos 5 models are the exceptions. Organisations with a zero-retention agreement that do not qualify for it with this model get an error until they turn retention on. They can do that for a single workspace, but it then covers every model used there. On Amazon Bedrock and Google Cloud the data stays with the cloud provider. Sonnet 5.6 is not on the list. The two pages do not give a reason.

**Why it matters:** if you handle client data under a no-retention promise, check this before switching the model name.

[Anthropic changelog](https://claude.com/changelog/claude-opus-5-6-data-retention) [9] · [Anthropic documentation](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) [10]

## Engineering practice

### A practical guide to building a team coding agent

LangChain published a step-by-step guide to one shared agent that codes in a sandbox and opens pull requests. It promotes the company's own LangSmith product, but several patterns work with any tool:

- Keep secrets out of the sandbox. A proxy adds them only to requests going to approved addresses.
- Keep one sandbox per conversation and clone the repository only if it is missing, so follow-up messages keep earlier edits.
- Set hard limits: the example stops after 50 model calls and 5 pushes in a run.
- Give the agent four GitHub tools, not all of them, and require a person's approval before it opens a pull request.
- Store facts about the repository and personal preferences in separate memories.

LangChain says that half of its own runs on this product are started by a schedule, not a person.

**Why it matters:** the limits, the proxy and the approval step can be copied into a small setup of your own.

[LangChain](https://www.langchain.com/blog/how-to-build-a-company-coding-agent) [11]

### Devin arrives on iPhone and iPad

Cognition released its Devin coding agent for iPhone and iPad on 22 December; the Android app is in open testing. You can start a session, get a notification when Devin needs an answer, and review and merge the pull request from the phone. The work runs in the cloud. The app is free, with Devin Pro at $25.99 a month inside it. Google Antigravity's phone apps came out on 21 December, and Grok Build's Android beta on 16 December.

**Why it matters:** three competing tools now treat the phone as a place to supervise agents. Reviewing a change properly on a small screen is still up to you.

[TechCrunch](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/) [12] · [Google](https://antigravity.google/blog/antigravity-mobile/) [13] · [Grok Build changelog](https://grok.com/product/build/changelog) [8]

## Security

### Forgejo Actions has an unpatched hole

Forgejo, the open source alternative to GitHub that you host yourself, says its Actions feature has a vulnerability with no fix yet. An attacker must be able to sign in. Codeberg, a public Forgejo host, says a Forgejo contributor found the flaw and used it against the Forgejo organisation there. It says no other users or organisations were affected. Neither post names affected versions. This was the state on Tuesday evening.

**Why it matters:** if you run a Forgejo server that others can sign in to, set `ENABLED=false` under `[actions]` until a fix is out.

[Codeberg](https://social.anoxinon.de/@Codeberg/117831508891479730) [14] · [Forgejo](https://floss.social/@forgejo/117831604053194879) [15]

### Google checks agent actions before they run, now in Antigravity

Google DeepMind described a security agent that inspects each action another agent wants to take, then allows it, denies it or asks the user. Most decisions are made by ordinary code; an AI model is called only selectively. It also looks up packages in a database of known malicious code, and tracks where files came from during a session. It is starting to roll out in Antigravity's Auto mode, for commands and web links. Google says that with existing safeguards it cut successful prompt injections by nearly three times, and nearly 99% of actions inside Google pass without interruption. The page gives no absolute attack rates.

**Why it matters:** rules in code first and a model second is a pattern you can use in your own agent. Google says no single safeguard stops every attack.

[Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) [16]

### Open Interpreter's build secrets were probably exposed

SafeDep reports that from 08:31 on 22 December, a GitHub account with write access to Open Interpreter pushed workflows that printed build secrets in three repositories. They asked for 22 secrets, including Apple, Azure and AWS release credentials. SafeDep thinks the account was compromised but cannot prove it. Theft is unconfirmed, because the logs are gone. It had found no altered release by 09:15 that morning.

**Why it matters:** pushing a branch was enough; nothing had to be reviewed or merged. Protect workflow files on all branches, and require a reviewer for environments that hold signing keys.

[SafeDep](https://safedep.io/blog/open-interpreter-ci-secret-theft) [17]

### W3C was breached through its own HTML validator

An attacker used a flaw in the Nu HTML Checker, which powers the W3C validator, to run commands on W3C servers on 19 December. They then moved through internal systems for 32 hours with keys and passwords found there. Password hashes, member records and some staff email were exposed. W3C says its specifications were not changed. The Hacker News reports a severity of 9.8 out of 10 and a fix in version 26.12.22.

**Why it matters:** if you host the checker as a web service, update it. If you have a W3C account, change that password wherever you reused it.

[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) [18] · [The Hacker News](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html) [19]

## Industry

### OpenAI shows how often its safety controls stopped its own research

OpenAI described how it now runs internal AI research. Every job that uses a model needs an approved safety case first, and a review can take weeks. Research with fleets of agents was paused from 10 September to 20 October. It restarted with a limit of 64 agents at once, raised to 2,048 on 28 October. OpenAI counts at least 41 pauses in model output from September to November. Failures of monitoring or other controls caused 33 of them; seven investigations into model behaviour caused the other eight. These are OpenAI's own figures.

**Why it matters:** this is a safety process with numbers attached, not only a promise. By this count, broken monitoring stopped work four times as often as model behaviour did.

[OpenAI](https://openai.com/index/openai-safety-cases-update/) [20]

## Briefly

- Mistral formed a science research team, Mistral Discovery. The company says that Mistral 5 Flash matched Claude Fable 5's perfect score on this year's maths olympiad for under $1, against $51. [Mistral](https://mistral.ai/news/mistral-discovery/) [21]
- On 21 December, OpenRouter added a setting that sends requests only to providers whose zero-retention claims have passed an audit or a vendor security check; it covers 127 models. [OpenRouter](https://openrouter.ai/blog/announcements/verified-zdr/) [22]
- An independent audit, updated 22 December, estimates that about 70% of the lines in Rattle, Anthropic's open source compiler project, are translated or re-implemented from open source code and formal specifications, and says one file lacks a credit. [Gary Gitton](https://www.garygitton.com/notes/rattle-lineage-audit) [23]
- The US Congress passed a bill restricting AI chip exports to China, 331 to 0 in the House; whether Trump will sign is unclear. ASML says it changes nothing for its operations right away. [ABC News](https://abcnews.com/Politics/house-vote-senate-passed-chip-export-control-package/story?id=139093252) [24] · [ASML](https://investor.asml.com/news-releases/news-release-details/asml-statement-match-act) [25]
- CyberPlayground tests nine frontier models on finding security holes in 90 real projects; the best found 61.7% of them. [Paper](https://huggingface.co/papers/2612.18102) [26]
- SpaghettiCodeBench measures how hard code written by models is to maintain: later changes succeeded 50.3% to 74.7% of the time, against 93.3% on reference code. [Paper](https://huggingface.co/papers/2612.25624) [27]
- Trail of Bits used OpenAI models to find a sandbox flaw in the web editor of the Lean proof language; it is fixed. [Trail of Bits](https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/) [28]

## References

1. SafeDep: pymilvus compromised on PyPI. [https://safedep.io/blog/pymilvus-pypi-compromise](https://safedep.io/blog/pymilvus-pypi-compromise)
2. JFrog: Milvus SDK on PyPI hijacked. [https://research.jfrog.com/post/pymilvus-pypi-compromise/](https://research.jfrog.com/post/pymilvus-pypi-compromise/)
3. Snyk: pymilvus 3.0.6 credential stealer. [https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/)
4. Google Antigravity: changelog. [https://antigravity.google/changelog](https://antigravity.google/changelog)
5. OpenCode: changelog. [https://opencode.ai/changelog](https://opencode.ai/changelog)
6. Pi: changelog. [https://pi.dev/changelog](https://pi.dev/changelog)
7. Claude Code: changelog. [https://code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)
8. Grok Build: changelog. [https://grok.com/product/build/changelog](https://grok.com/product/build/changelog)
9. Anthropic: Claude Opus 5.6 data retention. [https://claude.com/changelog/claude-opus-5-6-data-retention](https://claude.com/changelog/claude-opus-5-6-data-retention)
10. Anthropic: API and data retention. [https://platform.claude.com/docs/en/manage-claude/api-and-data-retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
11. LangChain: how to build a company coding agent. [https://www.langchain.com/blog/how-to-build-a-company-coding-agent](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)
12. TechCrunch: Devin on iPhone and iPad. [https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/)
13. Google: Antigravity mobile. [https://antigravity.google/blog/antigravity-mobile/](https://antigravity.google/blog/antigravity-mobile/)
14. Codeberg: statement on the Forgejo exploit. [https://social.anoxinon.de/@Codeberg/117831508891479730](https://social.anoxinon.de/@Codeberg/117831508891479730)
15. Forgejo: unpatched vulnerability in Actions. [https://floss.social/@forgejo/117831604053194879](https://floss.social/@forgejo/117831604053194879)
16. Google DeepMind: real-time security oversight for AI agents. [https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
17. SafeDep: Open Interpreter secret theft. [https://safedep.io/blog/open-interpreter-ci-secret-theft](https://safedep.io/blog/open-interpreter-ci-secret-theft)
18. W3C: security incident of 19-20 December 2026. [https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)
19. The Hacker News: W3C breach. [https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)
20. OpenAI: update on safety cases. [https://openai.com/index/openai-safety-cases-update/](https://openai.com/index/openai-safety-cases-update/)
21. Mistral: Mistral Discovery. [https://mistral.ai/news/mistral-discovery/](https://mistral.ai/news/mistral-discovery/)
22. OpenRouter: Verified ZDR. [https://openrouter.ai/blog/announcements/verified-zdr/](https://openrouter.ai/blog/announcements/verified-zdr/)
23. Gary Gitton: Rattle lineage audit. [https://www.garygitton.com/notes/rattle-lineage-audit](https://www.garygitton.com/notes/rattle-lineage-audit)
24. ABC News: House passes chip export controls. [https://abcnews.com/Politics/house-vote-senate-passed-chip-export-control-package/story?id=139093252](https://abcnews.com/Politics/house-vote-senate-passed-chip-export-control-package/story?id=139093252)
25. ASML: statement on the MATCH Act. [https://investor.asml.com/news-releases/news-release-details/asml-statement-match-act](https://investor.asml.com/news-releases/news-release-details/asml-statement-match-act)
26. Hugging Face Papers: CyberPlayground. [https://huggingface.co/papers/2612.18102](https://huggingface.co/papers/2612.18102)
27. Hugging Face Papers: SpaghettiCodeBench. [https://huggingface.co/papers/2612.25624](https://huggingface.co/papers/2612.25624)
28. Trail of Bits: Lean web editor sandbox. [https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/](https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/)

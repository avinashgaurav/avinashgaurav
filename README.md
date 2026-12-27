[Portfolio](https://avinash-portfolio-six-puce.vercel.app/hi/github) · [LinkedIn](https://www.linkedin.com/in/avinashgaurav) · [Substack](https://avigaurav.substack.com)

### Human-in-the-loop, for now.
AI reads and suggests; tested code makes the call. I publish the misses too: [the essay](ESSAY.md).

#### Projects

| Project | What it does | Tested |
|---|---|---|
| [Manti](https://github.com/avinashgaurav/manti) | Fact-checks AI-written docs against your notes. [Try it](https://avinashgaurav.github.io/manti/) · [Marketplace](https://github.com/marketplace/actions/manti-fact-check-ai-written-docs) · [npm](https://www.npmjs.com/package/@avinashgaurav/manti) | 93% of 799 self-planted mistakes; 61% on fresh docs |
| [taintwall](https://github.com/avinashgaurav/taintwall) | Safety layer between an AI agent and its tools: once it reads an email or web page, risky actions wait for your OK. Also guards any stdio MCP server, keeps API keys out of the AI app, and finds unguarded tools. [npm](https://www.npmjs.com/package/taintwall) | On AgentDojo, with a scripted agent that obeys every attack: the attacker's action ran 0/609 times with it, 609/609 without; ~1 approval per task with a perfect approver. No real-model result yet |
| [ClientLens](https://github.com/avinashgaurav/clientlens) | Sales copilot that fact-checks every pitch against your knowledge base | 0/13 planted false claims reached a doc; 0 of 5 decks on new cases (1 run) |
| [FollowThrough](https://github.com/avinashgaurav/followthrough) | Tracks promises made on client calls, each tied to an exact quote | In pilot with a sales team; found 76% of items on new cases |
| [EOD](https://github.com/avinashgaurav/EOD) | Builds your end-of-day update from files on your Mac | Used daily by 5 people; 0 of 10 new days claimed more than happened |
| [PM-OS](https://github.com/avinashgaurav/pm-os) | Templates and AI drafts for PRDs, roadmaps and OKRs. On [Build with Claude](https://www.buildwithclaude.com/plugin/pm-os) and [awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | Made-up figures down from 28 to 2; 5 made-up figures across 30 docs on new cases |
| [Bidline](https://github.com/avinashgaurav/bidline) | Compares supplier quotes through an MCP server with 58 tools, on the [official MCP Registry](https://registry.modelcontextprotocol.io); your Claude reads the quotes, code does the maths | Calculator matches a reference on 150/150 demo cells |

#### Open source

| Project | Who runs it | My change |
|---|---|---|
| [![inspect_ai](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?label=inspect_ai&logo=github&style=social)](https://github.com/UKGovernmentBEIS/inspect_ai) | UK AI Security Institute | **Feature in the sandbox code:** container names can leave out "inspect" and the task name ([#6868](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6868)) |
| [![claude-code-templates](https://img.shields.io/github/stars/davila7/claude-code-templates?label=claude-code-templates&logo=github&style=social)](https://github.com/davila7/claude-code-templates) | Top Claude Code registry | **Bug fix:** analytics counted each conversation's tokens once per message, inflating totals; now once per session ([#1822](https://github.com/davila7/claude-code-templates/pull/1822)) |
| [![inspect_ai](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?label=inspect_ai&logo=github&style=social)](https://github.com/UKGovernmentBEIS/inspect_ai) | UK AI Security Institute | **Docs fix:** the SGLang server example used the wrong setting ([#6866](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6866)) |

**Featured in:** [awesome-ai-security-tools](https://github.com/scadastrangelove/awesome-ai-security-tools), which added taintwall to its watchlist ([#452](https://github.com/scadastrangelove/awesome-ai-security-tools/pull/452)).

#### Background

- ZopDev Technologies, Technical PM (2025 to now)
- Jubilant Motorworks, Associate PM (2024 to 2025)
- PGDM E-Business, Welingkar · B.E. Computer Science, VTU

**Stack:** TypeScript · Python · Next.js · Expo · Claude API · MCP · Supabase · Vercel

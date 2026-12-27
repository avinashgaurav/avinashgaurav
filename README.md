[Portfolio](https://avinash-portfolio-six-puce.vercel.app/hi/github) · [LinkedIn](https://www.linkedin.com/in/avinashgaurav) · [Substack](https://avigaurav.substack.com)

### Human-in-the-loop, for now.
AI reads and suggests; tested code makes the call. I publish the misses too: [the essay](ESSAY.md).

#### Projects

| Project | What it does | Tested |
|---|---|---|
| [Manti](https://github.com/avinashgaurav/manti)<br>[![npm](https://img.shields.io/npm/v/%40avinashgaurav%2Fmanti?label=npm&color=cb3837)](https://www.npmjs.com/package/@avinashgaurav/manti) [![GitHub](https://img.shields.io/badge/GitHub-Marketplace-2da44e?logo=github)](https://github.com/marketplace/actions/manti-fact-check-ai-written-docs) | Fact-checks AI-written docs against your notes. [Try it](https://avinashgaurav.github.io/manti/) · [Marketplace](https://github.com/marketplace/actions/manti-fact-check-ai-written-docs) · [npm](https://www.npmjs.com/package/@avinashgaurav/manti) | 93% of 799 self-planted mistakes; 61% on fresh docs |
| [taintwall](https://github.com/avinashgaurav/taintwall)<br>[![npm](https://img.shields.io/npm/v/taintwall?label=npm&color=cb3837)](https://www.npmjs.com/package/taintwall) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-5a36e8)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.avinashgaurav/taintwall-mcp) | Safety layer between an AI agent and its tools: once it reads an email or web page, risky actions wait for your OK. Also guards any stdio MCP server, keeps API keys out of the AI app, and finds unguarded tools. [npm](https://www.npmjs.com/package/taintwall) | On AgentDojo, with a scripted agent that obeys every attack: the attacker's action ran 0/609 times with it, 609/609 without; ~1 approval per task with a perfect approver. No real-model result yet |
| [ClientLens](https://github.com/avinashgaurav/clientlens)<br>[![Chrome](https://img.shields.io/badge/Chrome-extension-1f6feb?logo=googlechrome)](https://github.com/avinashgaurav/clientlens) | Sales copilot that fact-checks every pitch against your knowledge base | 0/13 planted false claims reached a doc; 0 of 5 decks on new cases (1 run) |
| [FollowThrough](https://github.com/avinashgaurav/followthrough)<br>[![live](https://img.shields.io/badge/live-demo-0e8a16)](https://followthrough-hosted.vercel.app) | Tracks promises made on client calls, each tied to an exact quote | In pilot with a sales team; found 76% of items on new cases |
| [EOD](https://github.com/avinashgaurav/EOD)<br>[![macOS](https://img.shields.io/badge/macOS-app-555555?logo=apple)](https://github.com/avinashgaurav/EOD) | Builds your end-of-day update from files on your Mac | Used daily by 5 people; 0 of 10 new days claimed more than happened |
| [PM-OS](https://github.com/avinashgaurav/pm-os)<br>[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-d97757)](https://www.buildwithclaude.com/plugin/pm-os) | Templates and AI drafts for PRDs, roadmaps and OKRs. On [Build with Claude](https://www.buildwithclaude.com/plugin/pm-os) and [awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | Made-up figures down from 28 to 2; 5 made-up figures across 30 docs on new cases |
| [Bidline](https://github.com/avinashgaurav/bidline)<br>[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-5a36e8)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.avinashgaurav/bidline) [![MCP](https://img.shields.io/badge/MCP-58_tools-555555)](https://github.com/avinashgaurav/bidline) | Compares supplier quotes through an MCP server with 58 tools, on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.avinashgaurav/bidline); your Claude reads the quotes, code does the maths | Calculator matches a reference on 150/150 demo cells |

#### Open source

<table>
<tr>
<td valign="top" width="33%">

<a href="https://github.com/UKGovernmentBEIS/inspect_ai"><b>inspect_ai</b></a> <a href="https://github.com/UKGovernmentBEIS/inspect_ai"><img alt="stars" src="https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=social"></a><br>
Maintained by <b>UK AI Security Institute</b><br>
<a href="https://github.com/UKGovernmentBEIS/inspect_ai/pull/6868"><img alt="PR #6868 merged" src="https://img.shields.io/badge/PR_%236868-merged-8957e5?logo=github"></a> <a href="https://github.com/UKGovernmentBEIS/inspect_ai/pull/6866"><img alt="PR #6866 merged" src="https://img.shields.io/badge/PR_%236866-merged-8957e5?logo=github"></a>

Added an optional name prefix that keeps "inspect" and the task name out of sandbox containers. Fixed the SGLang docs example.

</td>
<td valign="top" width="33%">

<a href="https://github.com/davila7/claude-code-templates"><b>claude-code-templates</b></a> <a href="https://github.com/davila7/claude-code-templates"><img alt="stars" src="https://img.shields.io/github/stars/davila7/claude-code-templates?style=social"></a><br>
Maintained by <b>davila7</b><br>
<a href="https://github.com/davila7/claude-code-templates/pull/1822"><img alt="PR #1822 merged" src="https://img.shields.io/badge/PR_%231822-merged-8957e5?logo=github"></a>

Fixed analytics that counted each conversation's tokens once per message, which inflated totals.

</td>
<td valign="top" width="33%">

<a href="https://github.com/scadastrangelove/awesome-ai-security-tools"><b>awesome-ai-security-tools</b></a> <a href="https://github.com/scadastrangelove/awesome-ai-security-tools"><img alt="stars" src="https://img.shields.io/github/stars/scadastrangelove/awesome-ai-security-tools?style=social"></a><br>
Maintained by <b>scadastrangelove</b><br>
<a href="https://github.com/scadastrangelove/awesome-ai-security-tools/pull/452"><img alt="PR #452 merged" src="https://img.shields.io/badge/PR_%23452-merged-8957e5?logo=github"></a>

taintwall reviewed and added to the AI security tools watchlist.

</td>
</tr>
</table>

#### Background

- ZopDev Technologies, Technical PM (2025 to now)
- Jubilant Motorworks, Associate PM (2024 to 2025)
- PGDM E-Business, Welingkar · B.E. Computer Science, VTU

**Stack:** TypeScript · Python · Next.js · Expo · Claude API · MCP · Supabase · Vercel

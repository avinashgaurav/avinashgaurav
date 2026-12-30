[Portfolio](https://avinash-portfolio-six-puce.vercel.app/hi/github) · [LinkedIn](https://www.linkedin.com/in/avinashgaurav) · [Substack](https://avigaurav.substack.com)

### Human-in-the-loop, for now.
Technical PM at ZopDev (B2B SaaS and cloud FinOps). I build the AI tools I spec: AI reads and suggests; tested code makes the call. I publish the misses too: [the essay](ESSAY.md).

## Products

### AI safety and evals

- **[taintwall](https://github.com/avinashgaurav/taintwall)**: safety layer between an AI agent and its tools. Once it reads an email or web page, risky actions wait for your OK. Also guards any stdio MCP server, keeps API keys out of the AI app, and finds unguarded tools.<br>
  [![npm taintwall](https://img.shields.io/npm/v/taintwall?label=npm%20taintwall&color=cb3837)](https://www.npmjs.com/package/taintwall) [![npm taintwall-mcp](https://img.shields.io/npm/v/taintwall-mcp?label=npm%20taintwall-mcp&color=cb3837)](https://www.npmjs.com/package/taintwall-mcp) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-5a36e8)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.avinashgaurav/taintwall-mcp) [![LangChain docs](https://img.shields.io/badge/LangChain_docs-listed-1c3c3c?logo=langchain&logoColor=white)](https://docs.langchain.com/oss/javascript/integrations/middleware) [![Glama](https://glama.ai/mcp/servers/avinashgaurav/taintwall/badges/score.svg)](https://glama.ai/mcp/servers/avinashgaurav/taintwall) [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/avinashgaurav/taintwall)<br>
  *Tested:* on AgentDojo, with a scripted agent that obeys every attack, the attacker's action ran 0/609 times with it, 609/609 without; ~1 approval per task with a perfect approver. No real-model result yet.
- **[Manti](https://github.com/avinashgaurav/manti)**: fact-checks AI-written docs against your notes.<br>
  [![npm](https://img.shields.io/npm/v/%40avinashgaurav%2Fmanti?label=npm&color=cb3837)](https://www.npmjs.com/package/@avinashgaurav/manti) [![GitHub Marketplace](https://img.shields.io/badge/GitHub-Marketplace-2da44e?logo=github)](https://github.com/marketplace/actions/manti-fact-check-ai-written-docs) [![Try it](https://img.shields.io/badge/try_it-live-0e8a16)](https://avinashgaurav.github.io/manti/)<br>
  *Tested:* caught 93% of 799 self-planted mistakes; 61% on fresh docs.
- **[indian-pii-bench](https://github.com/avinashgaurav/indian-pii-bench)**: tests how well privacy tools find and hide Indian personal data such as Aadhaar, PAN and UPI IDs, on 840 made-up messages.<br>
  [![Dataset on Hugging Face](https://img.shields.io/badge/Hugging_Face-dataset-ffd21e?logo=huggingface)](https://huggingface.co/datasets/avinashgaurav/indian-pii-bench)

### Sales and procurement

- **[Bidline](https://github.com/avinashgaurav/bidline)**: compares supplier quotes through an MCP server with 58 tools; your Claude reads the quotes, code does the maths.<br>
  [![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-5a36e8)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.avinashgaurav/bidline) [![Glama](https://glama.ai/mcp/servers/avinashgaurav/bidline/badges/score.svg)](https://glama.ai/mcp/servers/avinashgaurav/bidline) [![MCP](https://img.shields.io/badge/MCP-58_tools-555555)](https://github.com/avinashgaurav/bidline)<br>
  *Tested:* calculator matches a reference on 150/150 demo cells.
- **[FollowThrough](https://github.com/avinashgaurav/followthrough)**: tracks promises made on client calls, each tied to an exact quote.<br>
  [![Live demo](https://img.shields.io/badge/live-demo-0e8a16)](https://followthrough-hosted.vercel.app)<br>
  *Tested:* in pilot with a sales team; found 76% of items on new cases.
- **[ClientLens](https://github.com/avinashgaurav/clientlens)**: sales copilot that fact-checks every pitch against your knowledge base.<br>
  [![Hosted](https://img.shields.io/badge/hosted-try_free-0e8a16)](https://clientlens-ai.vercel.app) [![Chrome extension](https://img.shields.io/badge/Chrome_extension-v1.1.0_release-1f6feb?logo=googlechrome&logoColor=white)](https://github.com/avinashgaurav/clientlens/releases/latest)<br>
  *Tested:* 0/13 planted false claims reached a doc; 0 of 5 decks on new cases (1 run).

### PM and productivity

- **[PM-OS](https://github.com/avinashgaurav/pm-os)**: templates and AI drafts for PRDs, roadmaps and OKRs.<br>
  [![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-d97757)](https://github.com/avinashgaurav/pm-os) [![Build with Claude](https://img.shields.io/badge/Build_with_Claude-listed-d97757)](https://buildwithclaude.com/plugin/pm-os) [![awesome-claude-skills](https://img.shields.io/badge/awesome--claude--skills-listed-555555)](https://github.com/karanb192/awesome-claude-skills)<br>
  *Tested:* made-up figures down from 28 to 2; 5 made-up figures across 30 docs on new cases.
- **[EOD](https://github.com/avinashgaurav/EOD)**: builds your end-of-day update from files on your Mac.<br>
  [![macOS app](https://img.shields.io/badge/macOS-app-555555?logo=apple)](https://github.com/avinashgaurav/EOD)<br>
  *Tested:* used daily by 5 people; 0 of 10 new days claimed more than happened.

## Open source contributions

Merged pull requests to other people's open source projects.

| Project | Stars | Type | Merged | What I did |
|---|---|---|---|---|
| [**inspect_ai**](https://github.com/UKGovernmentBEIS/inspect_ai)<br>UK AI Security Institute | [![stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=flat&label=%E2%98%85&color=555555)](https://github.com/UKGovernmentBEIS/inspect_ai) | Code + docs | [![PR #6868](https://img.shields.io/badge/PR_%236868-merged-8957e5?logo=github)](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6868) [![PR #6866](https://img.shields.io/badge/PR_%236866-merged-8957e5?logo=github)](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6866) | Added an optional name prefix that keeps "inspect" and the task name out of sandbox containers. Fixed the SGLang docs example. |
| [**claude-code-templates**](https://github.com/davila7/claude-code-templates)<br>davila7 | [![stars](https://img.shields.io/github/stars/davila7/claude-code-templates?style=flat&label=%E2%98%85&color=555555)](https://github.com/davila7/claude-code-templates) | Code fix | [![PR #1822](https://img.shields.io/badge/PR_%231822-merged-8957e5?logo=github)](https://github.com/davila7/claude-code-templates/pull/1822) | Fixed analytics that counted each conversation's tokens once per message, which inflated totals. |
| [**awesome-mcp-servers**](https://github.com/TensorBlock/awesome-mcp-servers)<br>TensorBlock | [![stars](https://img.shields.io/github/stars/TensorBlock/awesome-mcp-servers?style=flat&label=%E2%98%85&color=555555)](https://github.com/TensorBlock/awesome-mcp-servers) | Listing | [![PR #12949](https://img.shields.io/badge/PR_%2312949-merged-8957e5?logo=github)](https://github.com/TensorBlock/awesome-mcp-servers/pull/12949) | taintwall-mcp listed under Security. |
| [**awesome-ai-security-tools**](https://github.com/scadastrangelove/awesome-ai-security-tools)<br>scadastrangelove | [![stars](https://img.shields.io/github/stars/scadastrangelove/awesome-ai-security-tools?style=flat&label=%E2%98%85&color=555555)](https://github.com/scadastrangelove/awesome-ai-security-tools) | Listing | [![PR #452](https://img.shields.io/badge/PR_%23452-merged-8957e5?logo=github)](https://github.com/scadastrangelove/awesome-ai-security-tools/pull/452) | taintwall reviewed and added to the AI security tools watchlist. |

## Background

- ZopDev Technologies, Technical PM (2025 to now)
- Jubilant Motorworks, Associate PM (2024 to 2025)
- PGDM E-Business, Welingkar · B.E. Computer Science, VTU

**Stack:** TypeScript · Python · Next.js · Expo · Claude API · MCP · Supabase · Vercel

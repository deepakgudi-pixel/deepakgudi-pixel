# Deepak Gudi · Software Developer

I build **developer tools and full-stack web apps**. My work spans React and TypeScript interfaces, Node.js and Go services, and Python data pipelines.

I like giving people a way to check what software tells them. In **Sentinel**, you review the patch. In **ThreatLens**, you see how much evidence supports a risk score. In **Recall**, you can read the notes behind an AI answer.

[Portfolio](https://deepakgudi.vercel.app)　/　[Try Archflow](https://arch-flow.vercel.app)　/　[Get in touch](https://deepakgudi.vercel.app/#contact)

## [Sentinel](https://github.com/deepakgudi-pixel/Sentinel) · Code review on save

Save a file and Sentinel checks for exposed secrets, cross-site scripting and SQL injection. I built the local checks with **Node.js and Tree-sitter** so they run without an AI key.

For suggested fixes, I built a custom **MCP server**. You can inspect each proposed edit and approve or reject it before Sentinel writes to disk.

[Run the local demo →](https://github.com/deepakgudi-pixel/Sentinel#see-it-in-action)　/　[Source code →](https://github.com/deepakgudi-pixel/Sentinel)

## [ThreatLens](https://github.com/deepakgudi-pixel/Threatlens) · Threat intelligence in the terminal

**A low risk score means less when only one feed responds.** I built this Python CLI to show a 0–100 risk score alongside a separate confidence rating based on feed coverage.

ThreatLens checks an IP address or domain against six sources in parallel. Only threat feeds affect the score. Registration and location data give the analyst context.

[View a sample report →](https://github.com/deepakgudi-pixel/Threatlens/blob/main/docs/preview.svg)　/　[Source code →](https://github.com/deepakgudi-pixel/Threatlens)

## [Recall](https://github.com/deepakgudi-pixel/recall) · Ask questions across your Notion notes

Ask a question from the terminal and Recall can show you **the exact passages behind the answer**, along with how closely each matched your question.

I built a **Python** pipeline that splits notes into overlapping passages and stores their embeddings in **PostgreSQL with pgvector**. A **Go API** finds the closest passages by cosine distance and sends them to the language model with your question.

[See how retrieval works →](https://github.com/deepakgudi-pixel/recall#how-it-works)　/　[Source code →](https://github.com/deepakgudi-pixel/recall)

## Web applications

| Project | What I built |
| :--- | :--- |
| [Archflow](https://github.com/deepakgudi-pixel/arch-flow) | An interactive system design tool. Click a review finding to jump to the affected component in an AI-generated diagram. [Try it live →](https://arch-flow.vercel.app) |
| [ShiftSync](https://github.com/deepakgudi-pixel/shiftsync) | A scheduling app that broadcasts shift swaps over Socket.IO and snapshots pay rates and overtime rules so later changes preserve payroll history. |
| [CosmosLive](https://github.com/deepakgudi-pixel/cosmoslive) | A Next.js dashboard for tracking the ISS and Starlink satellites alongside upcoming launches and NASA imagery. |
| [PrepAI](https://github.com/deepakgudi-pixel/prepai) | A meal planner that turns a fridge photo into a pantry list and builds a weekly menu around nutrition goals. |

### Hi, I'm Madu (Chimdindu Madubuike)

I take a messy real-world problem, build the AI system that handles it end to end, wire it into the tools and data people already use, and run it with real users. Business student at ESCP (Paris, Turin, Berlin), founder of Cachet, President of the ESCP AI Society in Berlin. Looking for a Forward Deployed / Applied AI Engineer internship in Paris.

**What I've built**

- **[Cachet](https://cachetverify.com)**: a compliance tool for supplier due diligence. It requests a supplier's papers (questionnaire, registry and tax papers, certificates), reads each one as it arrives, and shows a reviewer what matches, what differs and what's missing. Claude proposes each finding; code keeps it only if its quote is in the paper word for word. Each case ends in a signed file an auditor can re-check without Cachet. Python engine and TypeScript case desk, 4,700+ automated tests. *Code private; walkthrough on request.*
- **[klimaschooljobs.com](https://klimaschooljobs.com)**: one of four live systems I shipped in seven weeks as an AI Deployment Engineer intern at Klima School: a work-study job board fed by a bot that collects new openings (200+ offers, 42 tests), with one-click Google sign-in.
- **Academics Hub**: a pipeline that reads my course platform, school mailbox and recorded lectures (transcribed on-device) every morning and extracts each deadline with its source quote and a confidence label. Native Mac app plus phone. Running daily since October 2026. *Code private; walkthrough on request.*
- **Agent System**: my multi-agent setup on Claude Code: 26 agents, 19 skills, about 27 scheduled jobs, MCP integrations (Gmail, Calendar, Drive, a read-only WhatsApp server I wrote), and hooks that block payments and hold every outbound send for a yes. *Code private; walkthrough on request.*
- **Mythos**: an LLM code reviewer that cannot bluff: a finder and an adversarial refuter in fresh contexts, and a deterministic engine that drops anything ungrounded. 280 tests. *Code private; walkthrough on request.*
- **[Airlock](https://github.com/Madu-P1/airlock)**: a pre-action gate for agent tool calls: allow, block or escalate to a human before the refund fires.

**How I work**: suggest by default, label every claim with how sure the system is, and never let the thing being graded edit the grader. Held-out tests, adversarial review, honest "couldn't check".

**Stack**: Python, TypeScript (React/Preact, Next.js), Swift (AppKit, Vision, PDFKit), SQLite, Supabase. Claude API and Claude Code (subagents, hooks, skills, MCP), faster-whisper, launchd, Vercel.

**Contact**: [LinkedIn](https://www.linkedin.com/in/chimdindu-madubuike) · chimdindu.madubuike@edu.escp.eu · based in Berlin, open to Paris

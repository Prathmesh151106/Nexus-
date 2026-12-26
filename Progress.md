📊 Project Progress — Vernacular FraudShield AI (Agent-Centric)

Project: Vernacular FraudShield AI
Status: Phase 0 — Planning & Requirements
Last Updated: 2026-12-26
Owner: Product & Engineering
Agent Framework: Perceive → Reason → Explain → Act autonomous loop

🎯 Project Snapshot
Field	Detail
Vision	A single, real-time, vernacular AI agent that perceives text/screenshot/audio input, reasons about fraud risk, explains it in simple local language, and acts by guiding victims to cybercrime reporting (1930) before damage occurs.
Target Users	Everyday Indian citizens, parents, senior citizens, non-technical users
Primary Problem	Fragmented, reactive, English-only fraud tools leave vulnerable users exposed to multimodal social engineering attacks
Current Phase	Requirements definition and architecture design (agent-centric)
Agent Loop	Perceive → Reason → Explain → Act
🗓️ Timeline & Milestones (Agent Development Phases)
Milestone	Target	Status	Notes
Problem statement finalized	2026-12-26	✅ Done	Based on user-provided problem statement
PRD drafted (agent-centric)	2026-12-26	✅ Done	prd.md — agent modules: Perception, Reasoning, Explanation, Action
Architecture drafted (agent-centric)	2026-12-26	✅ Done	architecture.md — Perceive → Reason → Explain → Act loop
Repository README created (agent-centric)	2026-12-26	✅ Done	README.md — agent overview and capabilities
MVP scope locked	Q1 2027	⏳ Pending	Depends on stakeholder review of agent PRD
MVP agent: text-only Perceive → Reason → Explain → Act	Q2 2027	⬜ Planned	Text perception, risk reasoning, vernacular explainer, 1930 action
Beta agent: image + audio perception added	Q3 2027	⬜ Planned	OCR/VL + ASR pipelines integrated into agent loop
GA agent: full multimodal + offline mode	Q4 2027	⬜ Planned	Full multimodal agent, client-side heuristics, mobile apps
1930 reporting integration (Action module)	Q3 2027	⬜ Planned	Direct shortcuts to cybercrime.gov.in and tel:1930
✅ Completed
 Problem statement documented
 Product Requirements Document (prd.md) — agent-centric
 System Architecture Document (architecture.md) — agent loop
 Repository README (README.md) — agent overview
🔲 In Progress
 Stakeholder review of agent PRD and architecture
 Selection of multimodal model stack (text / image / audio) for agent perception
 Language prioritization for vernacular explainer (Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, English)
 Agent loop latency optimization (Perceive → Reason → Explain → Act within target SLA)
⬜ Upcoming
Define dataset requirements for Indian fraud patterns (UPI screenshots, Digital Arrest audio, KYC messages, phishing links)
Prototype agent reasoning engine (Low / Medium / High / Critical risk scoring)
Design vernacular explanation templates per language for the Explainer module
Wireframe agent action flow: 1930 call, complaint link, pre-filled template
⚠️ Blockers & Open Decisions (Agent-Focused)
Item	Description	Owner	Needed By
Model selection	Choose between open-source multimodal models vs. proprietary API for agent perception/reasoning	ML Lead	Q1 2027
1930 API access	Confirm availability of official cybercrime reporting APIs vs. web-form shortcuts for agent action module	Product	Q2 2027
Data sourcing	Obtain labeled Indian fraud dataset (text, image, audio) for agent training/evaluation	Data Team	Q2 2027
Offline mode scope	Determine which agent checks run fully client-side (edge heuristics) vs. server-side	Engineering	Q1 2027
Vernacular quality	Native-speaker review of explainer output to avoid misleading translations in panic moments	Product/L10n	Q2 2027
🚀 Next Actions
Circulate prd.md and architecture.md to stakeholders for agent-centric review and sign-off.
Lock MVP agent feature scope based on feedback.
Begin spike on multimodal fraud-detection model candidates for the Perception module.
Draft vernacular explanation templates for top 5 Indian languages (Explainer module).
Prototype the agent Action module: 1930 deep-link and cybercrime.gov.in guidance flow.
📝 Notes
This is a pre-fraud prevention agent; it does not replace law enforcement or banks.
All user-facing messaging must be in simple vernacular language, not technical English (Explainer module requirement).
Privacy is a core requirement: sensitive OTPs, personal data, and media should not be stored unnecessarily (agent operates ephemerally).
The agent operates on a Perceive → Reason → Explain → Act loop; all four modules must be present for MVP.

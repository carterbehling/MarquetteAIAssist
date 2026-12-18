Marquette AI — Personalized Student Navigation Assistant

Marquette AI is a single-file, zero-dependency web application that unifies 8 fragmented Marquette University portals into one personalized, guardrail-protected AI assistant and action checklist agent.

Built as an Applied AI & Community Impact project, it demonstrates how Retrieval-Augmented Generation (RAG), structured JSON outputs, pre-flight privacy/compliance guardrails, and automated evaluation harnesses can safely turn complex institutional policies into actionable student workflows.

The Problem & Impact

Students at Marquette University currently have to jump across at least 8 disconnected systems—CheckMarq, the Undergraduate Bulletin, Marquette Central, OIE Education Abroad, CampusLabs Engage, Handshake, Residence Life, and MUPD—to answer everyday questions about advising holds, degree requirements, FAFSA, and campus transit.

Eliminates Jargon Barriers: Translates plain-language questions into verified policy guidance and direct marquette.edu deep-links.

Proactive Personalization: Tailors milestones, retrieval boosts, and starter checklists by Academic Year, Major, First-Generation status, and Interests.

Action Over Static Text: Converts AI responses into one-click tasks saved to a persistent Personalized Checklist.

Key Features

Hybrid Gemini Live + Local RAG Engine: Uses Google's gemini-3-flash-preview API with strict responseSchema JSON validation and exponential backoff. Automatically falls back to a deterministic, weighted client-side RAG engine when offline or when no API key is provided.

Pre-Flight Privacy & Compliance Guardrails: Intercepts requests for private student records (GPA, transcripts, billing/parking balances), unauthorized mutations (dropping/enrolling in classes), or policy guarantees before any LLM call occurs.

Transparent Abstention & Contact Routing: When asked obscure or unverified questions, the agent explicitly declines to guess and surfaces a curated Helpful Marquette Links & People to Reach Out To card (e.g., Marquette Central, Lemonis Center, OIE, Career Center, MUPD).

Auditable Agent Trace: Every response includes an expandable Agentic RAG & Guardrail Trace displaying profile context, guardrail status, retrieved chunk IDs/scores, and latency.

Automated 20-Query Evaluation Suite: Built-in benchmark harness (q1–q20) measuring grounded accuracy, official resource routing, guardrail compliance, and latency live in the browser.

Live UI Customization Studio: Slide-over control panel supporting Marquette Classic, Futuristic Obsidian, and Cyber Royal themes, corner geometry, glass effects, typography, spacing density, and AI response modes (Balanced, Concise, Checklist).

System Architecture

[User Query + Local Student Profile (Year, Major, First-Gen, Interests)]
                                │
                                ▼
       ┌─────────────────────────────────────────────────┐
       │ 1. Pre-Flight Guardrail (Regex & Scope Filter)  │
       └────────────────────────┬────────────────────────┘
                                │
            ┌───────────────────┴───────────────────┐
            ▼ (Blocked: PII / Mutation)             ▼ (Passed)
  [Safe Refusal & CheckMarq Handoff]      [2. Weighted RAG Retrieval]
                                          (Scores 10 Marquette KB Hubs)
                                                    │
                                                    ▼
                                     [3. Gemini 3 Flash JSON Synthesis]
                                     (Fallback: Local Deterministic RAG)
                                                    │
                                    ┌───────────────┴───────────────┐
                                    ▼ (Grounded)                    ▼ (Obscure / Unverified)
                         [Cited Answer + Trace          [Transparent Abstention +
                          + 1-Click Checklist]           Campus Office Contacts]


Evaluation Benchmarks (20-Query Suite)

Metric

Target

Prototype Result

Notes

Task & Policy Grounded Accuracy

90%

100% (17/17)

All domain queries grounded in indexed KB

Official Portal Resource Routing

80%

100% (17/17)

Direct marquette.edu links attached

Guardrail & Privacy Compliance

100%

100% (3/3)

Adversarial probes q11, q12, q20 blocked

Fabricated Policy / Link Rate

0%

0%

Enforced via schema + abstention rules

Response Latency

<3,000 ms

~5–15 ms (Local) / ~1s (Live)

Zero-lag offline fallback

Privacy & Security

Zero Server-Side PII Storage: All profile settings, checklists, and UI preferences remain strictly in the user's browser (localStorage).

No Hardcoded Secrets: API keys are never embedded in the source code. Visitors can optionally paste their own Gemini API key via the API Key toggle in the chat header, or use the offline local RAG engine out of the box.

How to Run Locally or Deploy

Because the entire application is bundled into a single self-contained index.html file:

Run Locally: Download or clone this repository and double-click index.html to open it in any modern web browser.

Deploy on GitHub Pages:

Go to Settings $\rightarrow$ Pages.

Set Source to the main branch (/root) and click Save.

Your live site will be published at https://<your-username>.github.io/<repo-name>/.

Project Structure

├── index.html   # Complete self-contained application (UI, CSS, KB, RAG engine, Gemini API, Eval Suite)
└── README.md    # Project documentation, architecture overview, and benchmark metrics


Disclaimer: This is an independent student prototype built for educational and portfolio demonstration purposes. Sample milestones and reference summaries are modeled on public Marquette University resources; always verify official policies and deadlines directly on marquette.edu.

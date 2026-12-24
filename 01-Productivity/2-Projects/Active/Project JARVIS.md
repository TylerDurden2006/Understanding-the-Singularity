---
type: project
id: P-03
aliases: [Project JARVIS, JARVIS, Personal AI OS, Digital JARVIS, Stark Command Core]
status: active
horizon: week
priority: P1
lane: build
goal: "[[G-05 AI engineering]]"
workspace: "[[01-Productivity/2-Projects/Active/P-03-JARVIS/01-Master-Architecture-and-2-Device-Topology|Digital JARVIS Architecture]]"
next: "Review the 6 Digital J.A.R.V.I.S. architecture volumes and interactive Canvas board in P-03-JARVIS/"
created: 2026-10-24
updated: 2026-12-03
---

[[01-Productivity/README|01-Productivity]] › [[01-Productivity/2-Projects/README|2-Projects]] › **Project JARVIS**

# Project J.A.R.V.I.S. — Digital Cognitive OS (Laptop + Phone)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 850" style="width:100%;height:auto;display:block;border-radius:12px;" role="img" aria-label="DIGITAL J.A.R.V.I.S. — COMPLETE SYSTEM ARCHITECTURE (LAPTOP + PHONE)">
  <defs>
    <linearGradient id="h1-bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#09101D"/><stop offset="100%" stop-color="#101C31"/></linearGradient>
    <pattern id="h1-grid" width="32" height="32" patternUnits="userSpaceOnUse"><path d="M 32 0 L 0 0 0 32" fill="none" stroke="#1B2A44" stroke-width="0.7" opacity="0.55"/></pattern>
    <marker id="h1-c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1L10 5L0 9z" fill="#38BDF8"/></marker>
    <marker id="h1-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1L10 5L0 9z" fill="#F59E0B"/></marker>
    <marker id="h1-v" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1L10 5L0 9z" fill="#A78BFA"/></marker>
    <marker id="h1-e" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1L10 5L0 9z" fill="#34D399"/></marker>
    <marker id="h1-r" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path d="M0 1L10 5L0 9z" fill="#FB7185"/></marker>
  </defs>
  <rect width="1280" height="850" rx="14" fill="url(#h1-bg)"/>
  <rect width="1280" height="850" rx="14" fill="url(#h1-grid)"/>
  <rect x="1" y="1" width="1278" height="848" rx="13" fill="none" stroke="#243656" stroke-width="1.5"/>
  <rect x="20" y="16" width="1240" height="56" rx="9" fill="#111B2E" stroke="#243656" stroke-width="1.2"/>
  <rect x="20" y="16" width="6" height="56" rx="3" fill="#38BDF8"/>
  <text x="40" y="40" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="18" font-weight="700" fill="#F1F5F9">DIGITAL J.A.R.V.I.S. — COMPLETE SYSTEM ARCHITECTURE (LAPTOP + PHONE)</text>
  <text x="40" y="61" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" fill="#94A3B8">All 7 functional layers, 3-Tier Meta-Orchestrator, 4-Tier Memory, Recursive Self-Improvement, Stark Trust &amp; 2-Device Sync in one view</text>
  <rect x="20" y="88" width="844" height="742" rx="12" fill="#111B2E" stroke="#38BDF8" stroke-width="1.6"/>
  <text x="36" y="111" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="13.5" font-weight="800" fill="#38BDF8">LAPTOP NODE — PRIMARY SOVEREIGN HOST (SINGLE CANONICAL WRITE-AUTHORITY)</text>
  <rect x="36" y="124" width="194" height="96" rx="8" fill="#162238" stroke="#38BDF8" stroke-width="1.3"/>
  <rect x="36" y="124" width="194" height="28" rx="8" fill="#38BDF8" opacity="0.16"/>
  <line x1="36" y1="152" x2="230" y2="152" stroke="#38BDF8" stroke-width="0.9" opacity="0.45"/>
  <text x="47" y="143" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">1. Full-Duplex Voice</text>
  <text x="47" y="169" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Echo subtract + &lt;250ms</text>
  <text x="47" y="185" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">2-stage &lt;100ms barge-in</text>
  <text x="47" y="201" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Heard-word rollback</text>
  <rect x="242" y="124" width="194" height="96" rx="8" fill="#162238" stroke="#38BDF8" stroke-width="1.3"/>
  <rect x="242" y="124" width="194" height="28" rx="8" fill="#38BDF8" opacity="0.16"/>
  <line x1="242" y1="152" x2="436" y2="152" stroke="#38BDF8" stroke-width="0.9" opacity="0.45"/>
  <text x="253" y="143" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">2. Workspace Eyes</text>
  <text x="253" y="169" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Static screen = 0% work</text>
  <text x="253" y="185" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">UI tree + visual reader</text>
  <text x="253" y="201" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Active window context</text>
  <rect x="448" y="124" width="194" height="96" rx="8" fill="#38121E" stroke="#FB7185" stroke-width="1.3"/>
  <rect x="448" y="124" width="194" height="28" rx="8" fill="#FB7185" opacity="0.16"/>
  <line x1="448" y1="152" x2="642" y2="152" stroke="#FB7185" stroke-width="0.9" opacity="0.45"/>
  <text x="459" y="143" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">3. Privacy Shield</text>
  <text x="459" y="169" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Runs strictly on-device</text>
  <text x="459" y="185" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Masks passwords/banks</text>
  <text x="459" y="201" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Stamps origin provenance</text>
  <rect x="654" y="124" width="194" height="96" rx="8" fill="#33220A" stroke="#F59E0B" stroke-width="1.3"/>
  <rect x="654" y="124" width="194" height="28" rx="8" fill="#F59E0B" opacity="0.16"/>
  <line x1="654" y1="152" x2="848" y2="152" stroke="#F59E0B" stroke-width="0.9" opacity="0.45"/>
  <text x="665" y="143" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">4. Live-Watch HUD</text>
  <text x="665" y="169" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Glance: calm status bar</text>
  <text x="665" y="185" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Inspect: live diffs/logs</text>
  <text x="665" y="201" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Direct voice/tap steer</text>
  <line x1="436" y1="172" x2="446" y2="172" stroke="#38BDF8" stroke-width="1.8" marker-end="url(#h1-c)"/>
  <rect x="36" y="240" width="488" height="86" rx="8" fill="#231942" stroke="#A78BFA" stroke-width="1.3"/>
  <rect x="36" y="240" width="488" height="28" rx="8" fill="#A78BFA" opacity="0.16"/>
  <line x1="36" y1="268" x2="524" y2="268" stroke="#A78BFA" stroke-width="0.9" opacity="0.45"/>
  <text x="47" y="259" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">5. PRIORITY-PREEMPTIVE EVENT BUS (ASYNCHRONOUS NERVOUS SYSTEM)</text>
  <text x="47" y="285" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.8" fill="#94A3B8">P0: Hard Kill-Switch &amp; Voice Barge-In (always preempts)  |  P1: Live User Turn (Laptop/Phone)</text>
  <text x="47" y="301" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.8" fill="#94A3B8">P2: Parallel Workers &amp; External Harnesses (bounded waves) |  P3: Idle Sleep &amp; Shadow Self-Tests</text>
  <rect x="538" y="240" width="310" height="86" rx="8" fill="#162238" stroke="#F59E0B" stroke-width="1.3"/>
  <rect x="538" y="240" width="310" height="28" rx="8" fill="#F59E0B" opacity="0.16"/>
  <line x1="538" y1="268" x2="848" y2="268" stroke="#F59E0B" stroke-width="0.9" opacity="0.45"/>
  <text x="549" y="259" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">6. Cognitive Economy (Proactivity)</text>
  <text x="549" y="285" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Utility = (Urgency x Impact x Deadline) - Focus</text>
  <text x="549" y="301" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Routes: Silent Log | Glance | Ping | Speak Now</text>
  <line x1="133" y1="222" x2="133" y2="238" stroke="#38BDF8" stroke-width="1.9" marker-start="url(#h1-c)" marker-end="url(#h1-c)"/>
  <line x1="545" y1="222" x2="420" y2="238" stroke="#FB7185" stroke-width="1.9" marker-end="url(#h1-r)"/>
  <line x1="693" y1="238" x2="745" y2="222" stroke="#F59E0B" stroke-width="1.9" marker-end="url(#h1-a)"/>
  <line x1="526" y1="283" x2="536" y2="283" stroke="#A78BFA" stroke-width="1.8" marker-start="url(#h1-v)" marker-end="url(#h1-v)"/>
  <rect x="36" y="344" width="812" height="176" rx="10" fill="#0C2E26" stroke="#34D399" stroke-width="1.3"/>
  <text x="50" y="366" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12.5" font-weight="800" fill="#34D399">7. 3-TIER COGNITIVE ROUTER &amp; SOVEREIGN META-ORCHESTRATOR (5-AXIS COMPLEXITY / PRIVACY / QUOTA ROUTING)</text>
  <line x1="280" y1="328" x2="280" y2="342" stroke="#A78BFA" stroke-width="2.0" marker-start="url(#h1-v)" marker-end="url(#h1-v)"/>
  <rect x="50" y="378" width="186" height="128" rx="8" fill="#162238" stroke="#38BDF8" stroke-width="1.3"/>
  <rect x="50" y="378" width="186" height="28" rx="8" fill="#38BDF8" opacity="0.16"/>
  <line x1="50" y1="406" x2="236" y2="406" stroke="#38BDF8" stroke-width="0.9" opacity="0.45"/>
  <text x="61" y="397" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Tier 1: Local GPUs</text>
  <rect x="188.4" y="383" width="39.6" height="18" rx="9" fill="#38BDF8" opacity="0.28" stroke="#38BDF8" stroke-width="0.8"/>
  <text x="208.20000000000002" y="395" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="700" fill="#F1F5F9">FAST</text>
  <text x="61" y="423" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">&lt;250ms voice reflex</text>
  <text x="61" y="439" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Routine &amp; private ops</text>
  <text x="61" y="455" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">100% offline survival</text>
  <text x="61" y="471" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">GPU load hysteresis</text>
  <rect x="248" y="378" width="186" height="128" rx="8" fill="#162238" stroke="#F59E0B" stroke-width="1.3"/>
  <rect x="248" y="378" width="186" height="28" rx="8" fill="#F59E0B" opacity="0.16"/>
  <line x1="248" y1="406" x2="434" y2="406" stroke="#F59E0B" stroke-width="0.9" opacity="0.45"/>
  <text x="259" y="397" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Tier 2: Frontier Cloud</text>
  <rect x="386.4" y="383" width="39.6" height="18" rx="9" fill="#F59E0B" opacity="0.28" stroke="#F59E0B" stroke-width="0.8"/>
  <text x="406.2" y="395" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="700" fill="#F1F5F9">DEEP</text>
  <text x="259" y="423" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Deep ambiguity &amp; strategy</text>
  <text x="259" y="439" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Multi-doc synthesis</text>
  <text x="259" y="455" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Redacted inputs only</text>
  <text x="259" y="471" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Quota failover gate</text>
  <rect x="446" y="378" width="200" height="128" rx="8" fill="#162238" stroke="#34D399" stroke-width="1.3"/>
  <rect x="446" y="378" width="200" height="28" rx="8" fill="#34D399" opacity="0.16"/>
  <line x1="446" y1="406" x2="646" y2="406" stroke="#34D399" stroke-width="0.9" opacity="0.45"/>
  <text x="457" y="397" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Tier 3: Ext. Harnesses</text>
  <rect x="598.4" y="383" width="39.6" height="18" rx="9" fill="#34D399" opacity="0.28" stroke="#34D399" stroke-width="0.8"/>
  <text x="618.1999999999999" y="395" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="700" fill="#F1F5F9">META</text>
  <text x="457" y="423" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Coding / research / web</text>
  <text x="457" y="439" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">1.Brief 2.Wave 3.Stream</text>
  <text x="457" y="455" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">4.Live Steer 5.Verify</text>
  <text x="457" y="471" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Swap harnesses anytime</text>
  <rect x="658" y="378" width="176" height="128" rx="8" fill="#162238" stroke="#34D399" stroke-width="1.3"/>
  <rect x="658" y="378" width="176" height="28" rx="8" fill="#34D399" opacity="0.16"/>
  <line x1="658" y1="406" x2="834" y2="406" stroke="#34D399" stroke-width="0.9" opacity="0.45"/>
  <text x="669" y="397" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Sandboxed Ops</text>
  <rect x="786.4" y="383" width="39.6" height="18" rx="9" fill="#34D399" opacity="0.28" stroke="#34D399" stroke-width="0.8"/>
  <text x="806.1999999999999" y="395" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="700" fill="#F1F5F9">SAFE</text>
  <text x="669" y="423" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Isolated local workspace</text>
  <text x="669" y="439" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Auto pre-change snapshot</text>
  <text x="669" y="455" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">1-step undo guarantee</text>
  <text x="669" y="471" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Bounded OS &amp; browser</text>
  <line x1="646" y1="442" x2="656" y2="442" stroke="#34D399" stroke-width="1.8" marker-start="url(#h1-e)" marker-end="url(#h1-e)"/>
  <rect x="36" y="538" width="396" height="122" rx="8" fill="#33220A" stroke="#F59E0B" stroke-width="1.3"/>
  <rect x="36" y="538" width="396" height="28" rx="8" fill="#F59E0B" opacity="0.16"/>
  <line x1="36" y1="566" x2="432" y2="566" stroke="#F59E0B" stroke-width="0.9" opacity="0.45"/>
  <text x="47" y="557" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">8A. 4-Tier Lifelong Memory &amp; Sleep Consolidation</text>
  <text x="47" y="583" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">T1 Active Attention (primacy/recency)  |  T2 Chronological Diary</text>
  <text x="47" y="599" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">T3 Meaning + Exact + Entity Graph (consensus ranked recall)</text>
  <text x="47" y="615" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">T4 Human-Readable Plain-Text Skill Playbook (versioned)</text>
  <text x="47" y="631" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Idle Sleep Loop: distills 2x+ wins into skills (&lt;10ms preempt)</text>
  <rect x="446" y="538" width="402" height="122" rx="8" fill="#231942" stroke="#A78BFA" stroke-width="1.3"/>
  <rect x="446" y="538" width="402" height="28" rx="8" fill="#A78BFA" opacity="0.16"/>
  <line x1="446" y1="566" x2="848" y2="566" stroke="#A78BFA" stroke-width="0.9" opacity="0.45"/>
  <text x="457" y="557" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">8B. Recursive Self-Improvement (4 Mutable Planes Only)</text>
  <text x="457" y="583" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Observes corrections, retries, slow turns &amp; harness faults</text>
  <text x="457" y="599" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Upgrades: 1.Memory Ranking 2.Routing 3.Skills 4.Briefs</text>
  <text x="457" y="615" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Shadow Sandbox Replay -&gt; Zero-Regression Gate -&gt; Canary</text>
  <text x="457" y="631" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Automatic 1-Step Rollback on any live metric drop</text>
  <line x1="234" y1="522" x2="234" y2="536" stroke="#F59E0B" stroke-width="1.9" marker-start="url(#h1-a)" marker-end="url(#h1-a)"/>
  <line x1="434" y1="599" x2="444" y2="599" stroke="#A78BFA" stroke-width="1.8" marker-start="url(#h1-v)" marker-end="url(#h1-v)"/>
  <line x1="647" y1="536" x2="647" y2="522" stroke="#A78BFA" stroke-width="1.9" stroke-dasharray="5,4" marker-end="url(#h1-v)"/>
  <line x1="36" y1="678" x2="848" y2="678" stroke="#FB7185" stroke-width="2.2" stroke-dasharray="8,5"/>
  <rect x="260" y="666" width="364" height="22" rx="11" fill="#38121E" stroke="#FB7185" stroke-width="1.2"/>
  <text x="442" y="681" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="800" fill="#FB7185">HARD SELF-MODIFICATION FIREWALL (NEVER CROSSED)</text>
  <rect x="36" y="698" width="400" height="116" rx="8" fill="#38121E" stroke="#FB7185" stroke-width="1.3"/>
  <rect x="36" y="698" width="400" height="28" rx="8" fill="#FB7185" opacity="0.16"/>
  <line x1="36" y1="726" x2="436" y2="726" stroke="#FB7185" stroke-width="0.9" opacity="0.45"/>
  <text x="47" y="717" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">9A. Graduated Stark Trust &amp; Taint Shield (Immutable)</text>
  <text x="47" y="743" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">L0 Read -&gt; L1 Sandbox -&gt; L2 Host -&gt; L3 External/Spend</text>
  <text x="47" y="759" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Slow clean-streak earn | Instant 1-strike drop on error</text>
  <text x="47" y="775" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Untrusted web/email data = [TAINTED] -&gt; blocks auto L2/L3</text>
  <text x="47" y="791" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Defeats indirect prompt injection structurally</text>
  <rect x="448" y="698" width="400" height="116" rx="8" fill="#38121E" stroke="#FB7185" stroke-width="1.3"/>
  <rect x="448" y="698" width="400" height="28" rx="8" fill="#FB7185" opacity="0.16"/>
  <line x1="448" y1="726" x2="848" y2="726" stroke="#FB7185" stroke-width="0.9" opacity="0.45"/>
  <text x="459" y="717" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">9B. Universal Hard Kill-Switch &amp; Audit Core (Immutable)</text>
  <text x="459" y="743" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">1-action Laptop shortcut OR 1-tap Phone remote halt</text>
  <text x="459" y="759" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Fires P0 Kill outside AI loop -&gt; stops sandboxes &amp; Tier-3</text>
  <text x="459" y="775" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Append-only tamper-evident audit &amp; snapshot ledger</text>
  <text x="459" y="791" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Never self-editable — requires explicit human sign-off</text>
  <line x1="438" y1="756" x2="446" y2="756" stroke="#FB7185" stroke-width="1.8" marker-start="url(#h1-r)" marker-end="url(#h1-r)"/>
  <rect x="880" y="218" width="106" height="432" rx="10" fill="#162238" stroke="#F59E0B" stroke-width="1.3" stroke-dasharray="5,4"/>
  <text x="933" y="244" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="11.5" font-weight="800" fill="#F59E0B">DIRECT LINK</text>
  <text x="933" y="261" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10" fill="#94A3B8">Zero 3rd Server</text>
  <line x1="866" y1="304" x2="1000" y2="304" stroke="#38BDF8" stroke-width="2.2" marker-end="url(#h1-c)"/>
  <text x="933" y="296" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="600" fill="#38BDF8">HUD &amp; Snapshots</text>
  <line x1="1000" y1="392" x2="866" y2="392" stroke="#F59E0B" stroke-width="2.2" marker-end="url(#h1-a)"/>
  <text x="933" y="384" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="600" fill="#F59E0B">Voice &amp; Outbox</text>
  <line x1="1000" y1="480" x2="866" y2="480" stroke="#A78BFA" stroke-width="2.2" marker-end="url(#h1-v)"/>
  <text x="933" y="472" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="600" fill="#A78BFA">L2/L3 Approvals</text>
  <line x1="1000" y1="568" x2="866" y2="568" stroke="#FB7185" stroke-width="2.4" marker-end="url(#h1-r)"/>
  <text x="933" y="560" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" font-weight="700" fill="#FB7185">P0 KILL-SWITCH</text>
  <text x="933" y="618" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" fill="#94A3B8">Encrypted Peer</text>
  <text x="933" y="634" text-anchor="middle" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="9.5" fill="#94A3B8">Idempotent IDs</text>
  <rect x="1002" y="88" width="258" height="742" rx="12" fill="#111B2E" stroke="#F59E0B" stroke-width="1.6"/>
  <text x="1018" y="111" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="13.5" font-weight="800" fill="#F59E0B">PHONE — COMPANION</text>
  <rect x="1018" y="128" width="226" height="134" rx="8" fill="#162238" stroke="#F59E0B" stroke-width="1.3"/>
  <rect x="1018" y="128" width="226" height="28" rx="8" fill="#F59E0B" opacity="0.16"/>
  <line x1="1018" y1="156" x2="1244" y2="156" stroke="#F59E0B" stroke-width="0.9" opacity="0.45"/>
  <text x="1029" y="147" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Mobile Voice &amp; Text</text>
  <text x="1029" y="173" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Same active session</text>
  <text x="1029" y="189" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Talk or type anywhere</text>
  <text x="1029" y="205" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Quick voice capture</text>
  <text x="1029" y="221" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Light cloud Q&amp;amp;A if</text>
  <text x="1029" y="237" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Laptop is asleep</text>
  <rect x="1018" y="278" width="226" height="134" rx="8" fill="#162238" stroke="#38BDF8" stroke-width="1.3"/>
  <rect x="1018" y="278" width="226" height="28" rx="8" fill="#38BDF8" opacity="0.16"/>
  <line x1="1018" y1="306" x2="1244" y2="306" stroke="#38BDF8" stroke-width="0.9" opacity="0.45"/>
  <text x="1029" y="297" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Live-Watch HUD Mirror</text>
  <text x="1029" y="323" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Glance status cards</text>
  <text x="1029" y="339" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Inspect active workers</text>
  <text x="1029" y="355" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Live diff previews</text>
  <text x="1029" y="371" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Mid-flight voice or</text>
  <text x="1029" y="387" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">tap steering</text>
  <rect x="1018" y="428" width="226" height="146" rx="8" fill="#38121E" stroke="#FB7185" stroke-width="1.3"/>
  <rect x="1018" y="428" width="226" height="28" rx="8" fill="#FB7185" opacity="0.16"/>
  <line x1="1018" y1="456" x2="1244" y2="456" stroke="#FB7185" stroke-width="0.9" opacity="0.45"/>
  <text x="1029" y="447" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Approval &amp; Kill Remote</text>
  <text x="1029" y="473" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Biometric L2/L3 confirm</text>
  <text x="1029" y="489" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Shows untrusted taint</text>
  <text x="1029" y="505" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">source clearly</text>
  <text x="1029" y="521" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">1-Tap P0 Emergency</text>
  <text x="1029" y="537" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Kill-Switch</text>
  <rect x="1018" y="590" width="226" height="222" rx="8" fill="#231942" stroke="#A78BFA" stroke-width="1.3"/>
  <rect x="1018" y="590" width="226" height="28" rx="8" fill="#A78BFA" opacity="0.16"/>
  <line x1="1018" y1="618" x2="1244" y2="618" stroke="#A78BFA" stroke-width="0.9" opacity="0.45"/>
  <text x="1029" y="609" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="12" font-weight="700" fill="#F1F5F9">Offline Cache &amp; Outbox</text>
  <text x="1029" y="635" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Read-only state mirror</text>
  <text x="1029" y="651" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Never mutates memory</text>
  <text x="1029" y="667" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">directly (0 split-brain)</text>
  <text x="1029" y="683" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Append-only queue</text>
  <text x="1029" y="699" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Stale-Intent TTL expiry</text>
  <text x="1029" y="715" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Unique Event IDs</text>
  <text x="1029" y="731" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">Auto-reconciles on wake</text>
  <text x="1029" y="747" font-family="Segoe UI, Inter, system-ui, -apple-system, sans-serif" font-size="10.5" fill="#94A3B8">1-step Laptop revoke</text>
</svg>

> [!abstract] Mission Brief
> Build a sovereign, 100% digital **J.A.R.V.I.S.** cognitive operating system that works beside you across your **Laptop and Phone** — modeled directly on how J.A.R.V.I.S. operates in Marvel films and comics.
> This architecture focuses strictly on **how every subsystem works functionally** (roles, control loops, memory mechanics, governance, and invariants) rather than transient tools, libraries, or hardware specs that change every year.

---

## Start Here — See the Entire System Together

- **Interactive Isometric Architecture Atlas (OPEN IN BROWSER):** [Digital J.A.R.V.I.S. Interactive Atlas (`atlas.html`)](file:///c:/Rishi's%20Second%20Brain/01-Productivity/2-Projects/Active/P-03-JARVIS/atlas.html) — One self-contained interactive visual explorer showing all 18 structures, 6 live animated packet flows (click any moving dot to inspect its payload), hover/pin inspection, "Go inside" step-by-step drills, and 10 progressive chapters. *(Text twin: [[01-Productivity/2-Projects/Active/P-03-JARVIS/SYSTEM|SYSTEM.md]])*
- **One-Page Visual Master Map (Markdown):** [[01-Productivity/2-Projects/Active/P-03-JARVIS/00-VISUAL-MASTER-MAP-How-JARVIS-Works-Together|How Digital J.A.R.V.I.S. Works Together (6-Panel Visual Map & Live Traces)]] — Read the whole Laptop + Phone organism and two end-to-end live walkthroughs inside Obsidian.
- **Interactive Visual Board (Obsidian Canvas):** [[01-Productivity/2-Projects/Active/P-03-JARVIS/JARVIS-Visual-Architecture-Board.canvas|JARVIS Visual Architecture Board (Interactive Canvas)]] — Zoomable, pan-ready Obsidian visual map linking all 6 volumes.

---

## Core Architectural Identity (6 Settled Laws)

1. **100% Digital on Laptop + Phone (Zero Third Server):** The **Laptop** is the Primary Sovereign Host and single canonical write-authority. The **Phone** is the Mobile Presence, Voice/HUD companion, approval remote, and expiring Outbox queue when the Laptop sleeps.
2. **Asynchronous Event-Driven Organism:** Not a turn-based chatbot. Voice listening, workspace observation, parallel workers, proactive monitoring, and idle consolidation run concurrently under strict priority preemption (`P0` Kill/Barge-In > `P1` User Turn > `P2` Workers > `P3` Idle Maintenance).
3. **3-Tier Sovereign Meta-Orchestrator:** Routine, fast, private, and offline tasks run on **Tier 1 (Local GPUs)**. Complex reasoning escalates through a privacy and quota gate to **Tier 2 (Remote Frontier Subscriptions)**. Heavy multi-step work dispatches to **Tier 3 (Pluggable External Specialist Agent Harnesses)** supervised, steered, and independently verified by J.A.R.V.I.S.
4. **Full-Duplex Voice + Live Workspace Awareness:** Sub-250ms local conversational reflex, sub-100ms click-free interruption with heard-word memory rollback, change-gated screen observation behind a local privacy shield, and a calm **Glance / Inspect** Live-Watch HUD on both devices.
5. **Lifelong 4-Tier Memory + Safe Recursive Self-Improvement:** Active attention budgeting, chronological logs, hybrid associative and relational recall, and inspectable plain-text skills — paired with idle sleep consolidation and a **shadow-tested self-improvement loop** across four mutable planes.
6. **Graduated "Stark Trust" Governance:** Capabilities earn autonomy slowly through verified clean streaks, drop back to confirmation immediately on a single error or override, block indirect prompt injection via an **Untrusted-Input Taint Shield**, and answer to an immutable **Hard Kill-Switch** on both Laptop and Phone.

---

## Architecture Volumes (`01-Productivity/2-Projects/Active/P-03-JARVIS/`)

Open these six volumes in order. Every volume includes inline ASCII visual schematics, bar charts, timelines, or heatmaps directly inside the note:

| Vol | Document | Inline Visual Charts Included | What You Learn |
|---|---|---|---|
| **00** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/00-Canon-Research-How-JARVIS-Operates-in-Movies-and-Comics\|00 — Canon Research: Movies & Comics]] | Canon Anatomy Map (MCU + Earth-616 -> 6 Pillars) | How J.A.R.V.I.S. operates across MCU films and Earth-616 comics, the Stark AI lineage, and the canonical rogue-AI safety lesson. |
| **01** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/01-Master-Architecture-and-2-Device-Topology\|01 — Master Architecture & 2-Device Topology]] | 2-Device Organism Blueprint · 4-State Sync & Sleep Flow | The 7 timeless subsystem boundaries, Laptop-Phone role split, sleep degradation, stale-intent expiry, and zero-conflict consistency. |
| **02** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/02-Sensory-Voice-and-Workspace-Perception\|02 — Sensory Voice, Perception & HUD]] | Latency Bar Chart · Barge-In Timeline · Perception Funnel · HUD Mockup | Human-speed voice physics, 2-stage barge-in, heard-word rollback, change-gated workspace vision, local privacy masking, and Glance/Inspect HUD. |
| **03** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/03-Three-Tier-Brain-and-Meta-Orchestrator\|03 — 3-Tier Brain & Meta-Orchestrator]] | 3-Tier Router & 5-Step Harness Flow · Cognitive Economy Heatmap | Routing across Local GPUs, Frontier Cloud, and External Specialist Harnesses, priority preemption, and the Cognitive Economy interruption gate. |
| **04** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/04-Lifelong-Memory-and-Self-Improvement-Engine\|04 — Lifelong Memory & Self-Improvement]] | 4-Tier Memory & Sleep Loop · 6-Step Self-Upgrade & Firewall | 4-tier memory, idle sleep-consolidation, and the 6-step shadow-tested recursive self-improvement loop separated from the immutable safety core. |
| **05** | [[01-Productivity/2-Projects/Active/P-03-JARVIS/05-Stark-Trust-Governance-and-Failure-Modes\|05 — Stark Trust Governance & Failure Modes]] | Graduated Trust Ladder · Taint Shield Flow · Kill-Switch Banner | Asymmetric graduated trust, Untrusted-Input Taint Shield against prompt injection, universal Laptop/Phone Kill-Switch, and 8 catastrophic failure defenses. |

---

## Connected Vault Nodes

- **Paired Skill:** [[01-Productivity/5-Skills/AI Engineering|AI Engineering & Directing Intelligence]]
- **Sibling App:** [[01-Productivity/2-Projects/Builds/Life-OS Cockpit App]] *(handles daily tasks and habits. The J.A.R.V.I.S. Live-Watch HUD runs standalone and can embed as a panel later)*
- **Merged Build Card:** [[01-Productivity/2-Projects/Builds/Project JARVIS (Merged Build)]]
- **Downstream Builds:** [[01-Productivity/2-Projects/Builds/Project Veronica (Autonomous R&D Swarm)|Project Veronica]] · [[01-Productivity/2-Projects/Builds/Reading Research and Board-of-Advisors AI Suite|AI Research Suite]]

---

## Engineering Log

- **2026-10-24:** Project opened. Absorbs registry rows SCI-14, SCI-15, SCI-24, SCI-25, and X-08.
- **2026-11-19:** Linked Hermes plain-text memory model, mobile voice dispatch, and `B-01` Cockpit App.
- **2026-11-22:** Merged `B-02` into `P-03` and promoted Project J.A.R.V.I.S. to active status.
- **2026-12-03:** Replaced the older AR-glasses and hardware-specific specs with a complete, **timeless, technology-agnostic 100% Digital J.A.R.V.I.S. Architecture (Laptop + Phone)** grounded in deep MCU + Earth-616 Marvel Comics canon research, 3-Tier Meta-Orchestration, Recursive Self-Improvement, Graduated Stark Trust, inline Unicode/ASCII visual charts, and a native Obsidian interactive `.canvas` board inside `P-03-JARVIS/`.

---

**Up:** [[01-Productivity/2-Projects/README|2-Projects]] · **Active Projects:** [[01-Productivity/2-Projects/Active/README|Active]] · **Command Center:** [[LIFE OS -- Command Center]]

# Telegram Business Personal Bot — Product Ideas

**Companion to `RESEARCH.md`.** That file covers the strategic landscape (vendors, pricing, adjacent markets, demand intensity). This file is the **product brief**: what real people are asking for, what to actually build, and what to avoid.

**Date.** May 2026.

---

## TL;DR

1. **The wedge has shifted.** Vendors sell "no-code constructor for SMB chatbots." Real Habr/vc.ru/dev.to builders are writing about something different: **"personal AI in MY Telegram that handles MY DMs when I can't, in MY voice, with MY memory, on MY hardware."** That's the ICP whitespace. Solopreneur-with-a-business-status is the entry; the *real* wedge is **"I'm drowning in DMs and want an AI clone that's actually me"**.

2. **Seven user-voice demands that vendors don't address well:**
   - Reply in the owner's exact tone/writing style
   - Selective hand-off (only ping me when it's actually hot)
   - Long memory across all DMs, semantically queryable
   - Local / privacy-first / "data never leaves my machine"
   - Own-the-bot model (no SaaS subscription lock-in)
   - Pre-digest of 100+ unread messages, not yet-another-FAQ-bot
   - Vertical-aware tone (psychologist ≠ realtor ≠ dropshipper)

3. **A meta-insight worth its own section**: the actual demand pattern goes **dev → solopreneur → SMB**, not the other way around. The OpenClaw / Minervasoft / dev.to lineage shows that devs build it for themselves first, then friends ask for it, then it productizes. GTM follows that path → ship dev-first OSS scaffolding first, hosted SaaS on top.

4. **Catalog**: 120 concrete bot capabilities, tagged 🟦 table-stakes / 🟨 underused / 🟩 open-whitespace. The 🟩 ones are where real product differentiation lives.

5. **Three packaged products** that recombine the catalog into shippable bundles — see §6.

---

## 1. The shift: vendor pitch vs. real builder voice

| | Vendor pitch (Salebot, BotHelp, SmartBotPro, Chat Data…) | Real builder voice (Habr, vc.ru, dev.to) |
|---|---|---|
| **Hero pain** | "Automate sales, capture leads, work 24/7" | *"Я тратил 5–6 часов в день в Telegram… одно и то же по 10 раз объяснять"* ([Minervasoft/habr 932432](https://habr.com/ru/companies/minerva_media/articles/932432/)) |
| **Voice** | Generic LLM with KB | *"бот имитировал мой стиль общения"* ([habr 918484](https://habr.com/ru/articles/918484/)) |
| **Memory** | 24h conversation context | *"working knowledge layer о ваших диалогах… анализ на месяцы и годы"* ([OpenClaw/habr 1005226](https://habr.com/ru/articles/1005226/)) |
| **Privacy** | Cloud, OpenAI-backed | *"локальная Gemma на Ollama, данные никуда не уходят"* ([habr 933284](https://habr.com/ru/companies/minerva_media/articles/933284/)) |
| **Pricing model** | $19–99/mo SaaS subscription | *"мой бот, мои правила… без ежемесячной платы и риска закрытия сервиса"* ([vc.ru/life/2611587](https://vc.ru/life/2611587-telegram-bot-dlya-avtomatizacii-prodazh)) |
| **Distribution** | Marketplace + paid ads | Dev writes Habr article → goes viral → SMB sees it → DMs the author |

Both views are right for different ICPs. The **opportunity** is the product that bridges them: dev-grade transparency/control + SMB-grade onboarding/pricing.

---

## 2. What real builders explicitly want (top 7 use cases with sources)

Ordered by frequency across the article corpus.

### 2.1 "Answer my DMs when I can't" — off-hours / overload
The single most-repeated motivation. Not about sales — about **personal time recovery**.
- *"бот, который принимает личные сообщения только в нерабочее время и использует ChatGPT для ответов"* — [habr 817331](https://habr.com/ru/articles/817331/)
- *"работаю до 2–3 ночи… хочу спать"* — [habr 933284](https://habr.com/ru/companies/minerva_media/articles/933284/)

### 2.2 "Answer in MY voice, indistinguishable from me"
Explicit, recurring. Vendors mention "AI replies as you" but nobody actually trains on personal style.
- *"чтобы бот имитировал стиль общения любого Telegram-пользователя"* — [habr 918484](https://habr.com/ru/articles/918484/)
- Frame from a vendor article that nails the desire: *"Как создать бота, чтобы никто не узнал, что это бот"* — [vc.ru/services/1161964](https://vc.ru/services/1161964-kak-sozdat-bota-chtoby-nikto-ne-uznal-chto-eto-bot-fichi-v-telegram-business)

### 2.3 "Summarize / pre-digest 100+ messages so I only read what matters"
Reading load > writing load for many builders.
- *"за несколько часов накапливается 100–300 сообщений… если вы не участвовали с начала, въехать сложно"* — [habr 1026656](https://habr.com/ru/articles/1026656/)
- Evening summary of dialogues is OpenClaw's flagship scenario — [habr 1005226](https://habr.com/ru/articles/1005226/)

### 2.4 "Qualify leads / take orders / push to CRM in personal DMs"
The classic SMB angle, but the case studies are more concrete than vendor copy.
- *"+30% выручки"* via amoCRM/Bitrix24/YCLIENTS push — [vc.ru/ai/2718142](https://vc.ru/ai/2718142-kak-ii-menedzher-v-telegram-uvelichivaet-vyruchku-biznesa-na-30)
- *"2 кнопки в Telegram убрали 80% рутины продаж"* — [vc.ru/ai/2715949](https://vc.ru/ai/2715949-keis-telegram-bot-ubral-rutinu-prodaj)
- *"из-за 140 рублей я собрал ИИ-продавца в Telegram"* — small e-com owner solving payment-mismatch pain ([vc.ru/ai/2715262](https://vc.ru/ai/2715262-avtomatizatsiya-prodazh-v-telegram-s-pomoshchyu-ii-prodavtsa))

### 2.5 "Long memory across all my dialogues, locally and privately"
Where OpenClaw / Minervasoft / dev.to k_b_ all converge.
- *"не просто .md-память, а векторная база с эмбеддингами"* — [habr 1005226](https://habr.com/ru/articles/1005226/)
- *"Zero-Knowledge AI assistant with long-term memory"* — [dev.to k_b_](https://dev.to/k_b_ffab23f94d5978f17ea53/i-built-a-telegram-bot-that-remembers-everything-but-knows-nothing-about-you-n95)

### 2.6 Vertical-specific tone
Each vertical has its own anxiety:
- Psychologists: *"чувствует себя навязчивым… теряет клиентов на этапе прогрева"* — [vc.ru/marketing/2110949](https://vc.ru/marketing/2110949-chat-boty-dlya-psikhologov)
- Realtors: 6-month deal cycle, *"не оставлять без ответа ни одно обращение"* — [vc.ru/marketing/1538033](https://vc.ru/marketing/1538033-chat-bot-dlya-rieltorov-i-agentstv-nedvizhimosti)
- Marketplace sellers: *"5 ботов в Telegram заменили мне менеджера по маркетплейсам"* — [vc.ru/id2298617/823959](https://vc.ru/id2298617/823959-5-botov-v-telegram-zamenili-mne-menedzhera-po-marketpleisam-chem-ya-polzuyus-i-kak-eto-podklyuchit)

### 2.7 "Don't lock me into a SaaS — let me own the bot"
Anti-vendor sentiment is a real undercurrent.
- *"мой бот, мои правила… без ежемесячной платы и риска закрытия сервиса"* — [vc.ru/life/2611587](https://vc.ru/life/2611587-telegram-bot-dlya-avtomatizacii-prodazh)
- After Anthropic cut OpenClaw access, a dev wrote his own TG+Claude bridge in days — [habr 1019914](https://habr.com/ru/articles/1019914/)

---

## 3. The catalog: 120 concrete bot capabilities

Tags: 🟦 table stakes (competitors already ship) · 🟨 underused (exists but rarely a hero feature) · 🟩 open (clear whitespace).

### 3.1 Replies & tone authenticity
1. **Voice-print mimic from sent history** — ingest last 2,000 outgoing messages, extract lexical fingerprint (emoji density, signature openers, sentence length), condition every draft. 🟨
2. **Per-contact tone memory** — casual with Marina, formal with Mr. Petrov; auto-switch register. 🟩
3. **Language-of-last-message lock** — if last 3 messages were Russian, force Russian even with EN KB. 🟦
4. **Draft-then-tap-send mode** — bot writes; the text appears as a typed-draft in the input box; owner taps send. 🟨
5. **15-second undo on autosend** — every autosent message retractable via a private control channel. 🟩
6. **Redact-on-error rewind** — owner replies `/oops`; bot edits/deletes bad message and posts correction. 🟩
7. **Tone-drift detector** — flags drafts statistically "not how the owner writes". 🟩
8. **Audit log channel** — every AI action mirrored to a private channel with diff view. 🟨
9. **Mood-aware delay** — angry inbound → 2-min thinking pause, softer tone. 🟩

### 3.2 Lead qualification & CRM
10. **Hot/Warm/Cold tagging trained on owner's closed deals** — classify new DMs against last 50 won/lost convos; ping owner for Hot. 🟨
11. **Intent extraction to structured row** — every inbound → Notion/Airtable row with budget/timeline/objection. 🟦
12. **Deal-stage state machine** — New → Qualified → Proposal → Won/Lost per contact, written back to CRM. 🟦
13. **Cross-channel contact graph** — same Marina from IG + TG + WA → unified profile via handle/phone. 🟩
14. **Dedup with fuzzy phone match** — catches `+7 916…` vs `8 916…` as same lead. 🟨
15. **Silent enrichment via username** — public TG bio, mutual groups → CRM. 🟩 *(privacy-sensitive)*
16. **Objection mining** — aggregate lost-deal reasons → weekly "top 3 objections" report. 🟩
17. **Stalled-deal radar** — Proposal-stage contact with 72h silence → tailored nudge draft. 🟨

### 3.3 Booking, calendar, reminders
18. **In-chat slot picker (Mini App)** — Cal.com availability inside the DM, no link-out. 🟦
19. **Soft-hold + deposit-confirm** — slot held 30 min; auto-released if Stars/TON deposit unpaid. 🟩
20. **No-show predictor** — score contacts on flake history; require deposit only for risky bookings. 🟩
21. **Smart reminder cadence** — T-24h text, T-2h voice in cloned voice, T-15min location ping. 🟨
22. **Auto-reschedule from "running late"** — detects "I'll be 20 min late" → asks calendar → new slot. 🟨
23. **Buffer enforcement** — refuses bookings violating "no calls before 11" even if owner manually offered. 🟩
24. **Group booking coordinator** — proposes mutual free slots from two calendars in the same DM. 🟩

### 3.4 Payments — TON, Stars, Stripe link
25. **Inline Stars invoice on intent** — "I want to buy" → Stars button in same thread. 🟦
26. **Tip jar trigger** — "thanks, that helped!" → Stars tip button. 🟩
27. **Paywall for premium reply** — first 3 questions free; 4th unlocks for 50 Stars. 🟩
28. **Deposit-then-meet flow** — consultation gated on TON deposit; auto-refund on >24h cancel. 🟨
29. **Subscription gate for VIP DMs** — monthly Stars sub keeps contact in priority queue. 🟩
30. **Refund-by-command** — `/refund` in chat → TON refund issued + confirmation posted. 🟨
31. **Currency normalizer** — "5000" → infers RUB vs USD from prior context, confirms before invoicing. 🟩

### 3.5 Voice, files, multimodal
32. **2-hour voice-note → 5-bullet summary** — long voice memo filed under client thread. 🟦
33. **Contract OCR with red-flag highlighter** — extract clauses, flag unusual indemnity. 🟨
34. **Screenshot understanding** — Cian listing screenshot → address/price/CRM. 🟩
35. **Voice reply in cloned voice (ElevenLabs)** — voice-out for voice-in. 🟨 *(risk-laden — disclosure required)*
36. **Image-catalog browse** — nail-design album served on demand from saved gallery. 🟦
37. **Receipt photo → expense row** — forwarded receipt → accounting sheet. 🟩
38. **Live transcript with sentiment overlay** — real-time text + emoji mood as voice plays. 🟩

### 3.6 Mini Apps inside chat
39. **Configurator widget** — pick color/size inline, no leaving DM. 🟨
40. **Mortgage / loan calculator** — realtor's lead enters income → max property price inline. 🟨
41. **Onboarding wizard** — 5-step Mini App: intake → consent → deposit → schedule → confirm. 🟩
42. **Paywall Mini App** — Stars-gated content viewer, no external site. 🟩
43. **Per-conversation generated Mini App** — LLM writes form schema on the fly based on missing info. 🟩 *(frontier)*

### 3.7 Channels + groups interplay
44. **DM-to-channel anonymised excerpt** — "a client just asked X" → owner's public channel as content fodder. 🟩
45. **Group-question deflector** — answer FAQ in-thread; DM the asker for follow-up. 🟨
46. **Office-hours group bot** — live Q&A: bot queues questions, owner picks which to answer, others get AI reply. 🟩
47. **Channel-post → DM conversation starter** — DM every reactor with personalised hook. 🟨 *(ToS-edge)*
48. **Group → CRM auto-tag** — joiners of owner's community group → tagged CRM contacts. 🟦

### 3.8 Outbound & warm-up
49. **Dormant-contact resurrection** — DM'd >90 days ago, never closed → personalised re-engagement draft. 🟨
50. **24-hour-window optimizer** — per-contact best send time inside allowed window, based on reply history. 🟩
51. **Birthday/anniversary nudges** — from CRM, auto-drafted (not auto-sent). 🟦
52. **Referral request after positive close** — 7 days post-payment → "intro me to anyone?" draft. 🟨
53. **Voice-note follow-up generator** — 15-sec voice draft in owner's cloned voice for manual send. 🟩

### 3.9 Trust, control, safety
54. **VIP-override list** — named contacts always escalate, never get AI replies. 🟦
55. **Time-of-day modes** — "Sleep 23:00–08:00: only emergency keywords wake me". 🟨
56. **Sensitive-topic refusal** — medical/legal/financial bots refuse past confidence threshold. 🟨
57. **AI-disclosure toggle** — append "[auto-reply]" suffix; or remove when impersonating. 🟩
58. **Compliance preset packs** — lawyer (no legal advice), doctor (HIPAA-style refusals), financial advisor (no investment recs). 🟩
59. **Two-message rule** — never sends >2 consecutive messages without owner approval. 🟩
60. **Profanity / boundary detector** — harassment → mute + alert with summary. 🟨

### 3.10 Privacy & data residency
61. **Local-Ollama mode** — inference on owner's Mac mini; only TG API calls leave device. 🟩
62. **E2EE memory vault** — vector store encrypted with owner-held key; SaaS can't read. 🟩
63. **No-storage ephemeral mode** — read, reply, forget within 5 min; only structured CRM rows persist. 🟩
64. **GDPR / 152-FZ export & purge** — `/forget marina@` clears vector entries; one-click export. 🟨
65. **Russian-jurisdiction hosting** — explicit selectable region, critical for RU realtors/lawyers. 🟩

### 3.11 Analytics & ops
66. **Missed-leads dashboard** — inbound DMs without reply within X min. 🟨
67. **AI-vs-human reply mix gauge** — % autosent vs typed; alert on creep. 🟩
68. **Response-time SLA heatmap** — hour × weekday grid. 🟨
69. **Deal-loss-reason word cloud** — from post-mortems. 🟩
70. **Conversation funnel by stage** — where do chats die? 🟦
71. **"Phantom hours saved" counter** — estimates time saved vs typing. 🟨

### 3.12 Multi-account / agency
72. **White-label per coach** — agency resells to 50 coaches, each own branding + data silo. 🟦
73. **Per-client analytics roll-up** — agency dashboard with per-business KPIs. 🟨
74. **Role-based audit trail** — VA reads-only; manager overrides. 🟨
75. **Bulk KB sync** — franchise pushes price-list update to 30 franchisee bots. 🟩

### 3.13 Vertical AI companions
**Real estate** (76–77) — listing-link parser pulling property data from Cian/Avito URL; viewing-route optimiser batching same-day showings. 🟩 / 🟩 · backed by [vc.ru/marketing/1538033](https://vc.ru/marketing/1538033-chat-bot-dlya-rieltorov-i-agentstv-nedvizhimosti)

**Coaching/consulting** (78–79) — session-prep brief 30 min before call summarising client's recent voice notes; homework follow-up pinging between sessions. 🟨 / 🟩 · backed by [vc.ru/marketing/2110949](https://vc.ru/marketing/2110949-chat-boty-dlya-psikhologov)

**Online tutoring** (80–81) — auto-graded homework photo → marked PDF reply; per-student progress thread auto-shared with parent. 🟨 / 🟩

**Fitness training** (82–83) — form-check from gym video with overlay; daily compliance ping detecting "skipped" excuses, adapts plan. 🟩 / 🟩

**Beauty/medical/dental** (84–85) — pre-procedure consent Mini App; post-procedure recovery photo intake + AI triage. 🟨 / 🟩

**Dropshipping/Shopify** (86–87) — order-status lookup from order# in chat; abandoned-cart rescue DM with one-tap Stars checkout. 🟦 / 🟨

**Lawyer/notary** (88–89) — refuses advice, builds structured case-fact sheet; deadline calendar scanning uploaded court papers for filing dates. 🟩 / 🟩

**Agency/SMM** (90–91) — client-approval flow for drafts inline; weekly client-report Mini App. 🟨 / 🟨

**Creator/OF** (92–93) — tiered Stars paywall (text-free, photo-50, custom-500); fan-segmentation by spend with VIP whisper-mode. 🟩 / 🟩

**Financial advisor** (94–95) — suitability questionnaire gating advice; portfolio-photo OCR for sanity check (with disclaimers). 🟩 / 🟩

**Recruiting/HR** (96–97) — CV-from-voice intake (3 min speech → structured CV); auto-screening Q&A with score posted to ATS. 🟨 / 🟩

**Marketplace sellers (WB/Ozon)** (98) — auto-respond to Avito/Ozon-redirected DMs with stock checks and dispatch ETAs. 🟩 · backed by [vc.ru/id2298617/823959](https://vc.ru/id2298617/823959-5-botov-v-telegram-zamenili-mne-menedzhera-po-marketpleisam-chem-ya-polzuyus-i-kak-eto-podklyuchit)

### 3.14 Network effects & growth
99. **In-chat referral code** — `t.me/owner?start=ref_marina`; native attribution. 🟨
100. **"Bot replied on behalf of X" attribution footer** — opt-in mild advertising. 🟩
101. **Mutual-bot handshake** — two owners' bots meet → exchange structured intro. 🟩 *(frontier)*

### 3.15 Voice-memo training (the OpenClaw vector)
102. **"Teach me by example" memo** — forward a customer message, record voice "answer this kind of thing like this" → stored as few-shot example. 🟩
103. **Live correction loop** — owner edits bot draft → bot diff-learns and updates persona prompt. 🟨
104. **End-of-day voice debrief** — "today felt off, X client was upset because Y" → memory updates. 🟩

### 3.16 Cross-tool sync
105. **Notion two-way thread mirror** — each contact thread mirrored to a Notion page editable both sides. 🟨
106. **Linear/Trello card from "let's do X" detection** — task language → card with deep-link back. 🟩
107. **Pipedrive/AmoCRM/Kommo push** — bidirectional pipeline sync (CIS table stakes). 🟦
108. **Slack/Discord cross-post for team alerts** — Hot lead → team ping with TG deep-link. 🟨
109. **Obsidian/Apple Notes export** — daily markdown digest to owner's PKM. 🟩

### 3.17 Geography & localisation
110. **Auto-translate preserving intent** — EN KB serves RU leads in fluent RU. 🟦
111. **Per-contact language memory** — Marina once wrote English; bot remembers she's RU-first. 🟨
112. **Currency auto-convert in invoices** — lead in Turkey gets TRY, owner books USD. 🟨
113. **Country-compliance preset** — RU footer "не является публичной офертой"; EU GDPR opt-out. 🟩
114. **Timezone-aware everything** — scheduling in counterpart's TZ, never owner's by accident. 🟦

### 3.18 Frontier
115. **LLM-generated Mini App on the fly** — "we need a quick poll for these 4 dates" → bot generates Web App schema, renders inline. 🟩
116. **Voice-agent on TG audio call** — bot picks up call when owner busy, runs convo, transcribes. 🟩
117. **Calendar-event-triggered proactive DM** — "lunch with Pavel" → 1h before, bot DMs Pavel "running on time, see you at…" in owner's voice. 🟩
118. **Scheduled "as you" message** — owner: "tell Marina at 9am I'm thinking of her project" → stored & sent from owner's account. 🟩
119. **Cross-chat pattern surfacing** — "3 leads this week asked about your Bali retreat; consider posting about it". 🟩
120. **Federated learning across owners (opt-in)** — coaches share anonymised "what works" templates; bot improves cohort-wide. 🟩

---

## 4. Top 10 wedges (novelty × demand × feasibility)

1. **Voice-memo training loop (#102–104)** — speaking corrections > writing prompts. Highest stickiness vector. Direct article backing: OpenClaw/dev.to cluster.
2. **Hot/Warm/Cold tagger trained on owner's own closed deals (#10)** — concrete demo, ROI obvious for solo sales.
3. **Deposit-then-meet with TON/Stars (#19 + #28)** — Telegram-native moat, no Stripe, kills no-shows for coaches/medics.
4. **Draft-then-tap-send + 15-sec undo (#4 + #5)** — answers the #1 trust objection elegantly.
5. **Vertical compliance presets — lawyer/doctor/finance (#58)** — these verticals have money and won't touch general-purpose bots.
6. **Realtor listing-link parser + route optimiser bundle (#76–77)** — vc.ru shows real-estate is a proven TG vertical with demo-able pain.
7. **Creator-economy tiered Stars paywall (#92)** — rides Stars hype; OF-style creators are migrating to TG.
8. **Local-Ollama / data-residency tier (#61 + #65)** — premium price-point unlocks RU + EU regulated buyers. Strongly demanded in Habr corpus.
9. **Calendar-event-triggered proactive DM (#117)** — genuinely novel; nobody else acts on owner's calendar to write outbound.
10. **Long-memory vector layer with daily summary (#5 of brainstorm + OpenClaw pattern)** — most-requested in user voices; almost nobody productizes it cleanly.

## 5. Top 5 anti-patterns

1. **Mass cold outbound from connected account.** Telegram will ban; users will rage. Don't.
2. **Deepfake voice replies without explicit disclosure.** Reputational landmine, scam-enabler, regulatory bait.
3. **Silent enrichment via mutual-group scraping.** Privacy creep, ToS-grey, trust-killer.
4. **Full-autonomy agent mode on payments.** One hallucinated invoice = lost customer + chargeback. Always human-in-the-loop on money out.
5. **Multi-tenant pretending to be one bot.** Telegram's one-bot-per-business-account rule means agency hacks end in bans.

---

## 6. Three packaged product configurations

Each is a recombination of catalog items above. Pick one to anchor positioning; the rest become add-ons.

### Package A — "Personal AI Twin for Telegram" (recommended starting wedge)
**Positioning:** "Your AI clone for Telegram DMs. Sounds like you, remembers like you, sleeps when you sleep."

Core: #1 voice-print mimic · #2 per-contact tone · #4 draft-then-tap-send · #5 15-sec undo · #54 VIP override · #55 sleep mode · #102–104 voice-memo training · #5-brainstorm long memory · #61 local Ollama option

**Why this first:** Highest signal in user-voice research. Habr + dev.to corpus shows this is what builders are already building for themselves. Build the OSS scaffolding (dev love), wrap in a hosted SaaS for the next ICP layer (solopreneurs).

**Pricing:** $29/mo flat, with $0 self-hosted OSS tier as funnel.

### Package B — "RealtorOS" (vertical-AI play)
**Positioning:** "Your AI assistant for Telegram property leads. Never miss a buyer at 2am."

Core: #34 screenshot understanding · #76 listing-link parser · #77 viewing-route optimiser · #18 in-chat slot picker · #19 soft-hold + deposit · #21 smart reminders · #107 AmoCRM/Bitrix24 push · #110 auto-translate

**Why:** 6-month deal cycles → high LTV. 917-min average response = quantified pain. Russian market is huge and pays. Real estate cited specifically in 4+ vc.ru articles.

**Pricing:** ₽3,000/mo or $40/mo flat.

### Package C — "Creator Concierge" (Telegram-native moat)
**Positioning:** "Run your fanbase on Telegram. AI chats, Stars paywalls, no Meta fees."

Core: #25 Stars invoice on intent · #27 paywall for premium reply · #29 subscription gate · #36 image-catalog browse · #42 paywall Mini App · #92–93 OF tier + fan segmentation · #100 attribution footer · #57 AI-disclosure toggle

**Why:** The biggest Telegram-native moat (Stars + Mini Apps + 2GB files). Creators are migrating from Meta. Revenue-share model on Stars unlocks unique pricing.

**Pricing:** $0 base + 5% Stars revenue share, or $49/mo flat.

### Honorable mentions (worth bookmarking, not v1)
- **Regulated Pro Suite** (lawyer/doctor/financial advisor compliance presets, local LLM, audit log, jurisdiction-locked hosting) — $150–300/mo premium tier. High value but slow sales cycle.
- **Telegram-Native CRM** (cross-channel contact graph + state machine + objection mining + missed-leads dashboard) — $25–50/seat for small sales teams.

---

## 7. The meta-insight: dev → solopreneur → SMB GTM

The most striking pattern in the article corpus is that **the real demand wave is led by developers building for themselves**, not by SMBs buying SaaS. Examples:
- [Minervasoft / habr 933284](https://habr.com/ru/companies/minerva_media/articles/933284/): IT-pro writes a personal Gemma3 bot to answer his own DMs because he can't sleep
- [OpenClaw lineage](https://dev.to/btechnik/i-built-a-personal-ai-assistant-with-a-telegram-bot-using-openclaw-heres-how-2am3): devs glue Claude + Telegram for personal assistants, others adopt
- [habr 1019914](https://habr.com/ru/articles/1019914/): when Anthropic killed OpenClaw, a dev rebuilt a replacement in days
- [arlanrakh/talk-to-girlfriend-ai](https://github.com/arlanrakh/talk-to-girlfriend-ai): viral OSS project for personal dating-DM overload

These are not SMB buyers. They're developers who **publish on Habr, others read the article, the comments section becomes a mini-marketplace**. Then friends ask the dev to set it up for them. Then the dev considers productizing.

**Implication for GTM:**
1. **Ship an OSS scaffolding first.** A minimal repo that connects to Telegram Business, has the voice-print mimic + memory + local-LLM toggle. Get devs to fork, star, write Habr articles about it.
2. **Layer a hosted SaaS on top.** For solopreneurs who don't want to self-host. Same code path. Pay-once or $29/mo.
3. **Layer agency white-label on top of that.** For freelancers reselling to coaches.

This is the inverse of what every existing vendor is doing (sell SaaS top-down). It's slower to monetise but defensible: you own developer mindshare *and* SMB conversion.

**Builders to watch / partner with / hire** (from corpus):
- **OpenClaw_Lab** — most prolific Habr author on TG + AI ([profile](https://habr.com/ru/users/OpenClaw_Lab/articles/))
- **Minervasoft** corporate blog on Habr — 2 viral pieces in the lineage
- **AbhiTheModder, MahdyarEn, 7azmi** on GitHub — early `business_connection` OSS implementers
- **btechnik, onin, k_b_** on dev.to — English-language OpenClaw cluster

---

## 8. What still needs validation (next steps)

Cheap experiments to run before committing:

1. **The voice-print prototype.** Build a CLI that ingests a Telegram export of someone's last 1,000 sent messages, generates 5 replies to seeded inbound DMs, sends to 10 candidate users. Question: do they say "this sounds like me" or not? 1–2 day build, very high signal.
2. **Habr article + OSS scaffolding launch.** Publish a "I built X" Habr post in Russian with the OSS repo link. Measure stars, forks, comments. Use the comment section to find the next 10 ICP interviewees.
3. **Vertical pilot — pick one.** Realtor or coach. Run 5 free pilots, all-in support. Document case studies. Use those as content seeds.
4. **TON/Stars demo video.** 90-second screen recording of "AI qualifies the lead → drops Stars button → buyer pays inline." First product with that demo wins the keyword search.
5. **The "long memory + nightly digest" experiment.** Single-user prototype that summarises yesterday's DMs every morning at 8am. Test on yourself for a week. If you want to keep it, that's the signal.

---

## 9. Sources (new in this round; complements RESEARCH.md sources)

### User-voice articles (Habr / vc.ru)
- [habr 817331 — Aiogram autoresponder for Business](https://habr.com/ru/articles/817331/)
- [habr 918484 — AI autoresponder imitating personal style](https://habr.com/ru/articles/918484/)
- [habr 932432 — Minervasoft "personal assistant saved hours"](https://habr.com/ru/companies/minerva_media/articles/932432/)
- [habr 933284 — Minervasoft Gemma 3 on Ollama](https://habr.com/ru/companies/minerva_media/articles/933284/)
- [habr 1005226 — OpenClaw + memU vector memory](https://habr.com/ru/articles/1005226/)
- [habr 871606 — "Beware of Telegram Premium users" privacy piece](https://habr.com/ru/articles/871606/)
- [habr 1026656 — "Tired of reading 100+ messages" summary bot](https://habr.com/ru/articles/1026656/)
- [habr 1019914 — Claude Max OAuth replacement after OpenClaw cutoff](https://habr.com/ru/articles/1019914/)
- [habr 969698 — aiogram 3.x for SMB tutorial](https://habr.com/ru/articles/969698/)
- [habr 973884 — Userbot mining trends and pains from public chats](https://habr.com/ru/articles/973884/)
- [vc.ru/ai/2715262 — "140 ruble AI seller" case](https://vc.ru/ai/2715262-avtomatizatsiya-prodazh-v-telegram-s-pomoshchyu-ii-prodavtsa)
- [vc.ru/ai/2715949 — "2 buttons removed 80% of sales routine"](https://vc.ru/ai/2715949-keis-telegram-bot-ubral-rutinu-prodaj)
- [vc.ru/ai/2718142 — "1 AI manager = +30% revenue"](https://vc.ru/ai/2718142-kak-ii-menedzher-v-telegram-uvelichivaet-vyruchku-biznesa-na-30)
- [vc.ru/life/2611587 — "My bot, my rules" anti-SaaS post](https://vc.ru/life/2611587-telegram-bot-dlya-avtomatizacii-prodazh)
- [vc.ru/life/2727547 — "Fired transcriber assistant, saved ₽50k"](https://vc.ru/life/2727547-kak-bot-v-telegram-zamenil-assistenta-i-sekonomil-50000-rublej)
- [vc.ru/marketing/1538033 — Real estate chatbot](https://vc.ru/marketing/1538033-chat-bot-dlya-rieltorov-i-agentstv-nedvizhimosti)
- [vc.ru/marketing/2110949 — Chatbots for psychologists](https://vc.ru/marketing/2110949-chat-boty-dlya-psikhologov)
- [vc.ru/id2298617/823959 — "5 bots replaced my marketplace manager"](https://vc.ru/id2298617/823959-5-botov-v-telegram-zamenili-mne-menedzhera-po-marketpleisam-chem-ya-polzuyus-i-kak-eto-podklyuchit)
- [vc.ru/services/1161964 — "Bot nobody knows is a bot"](https://vc.ru/services/1161964-kak-sozdat-bota-chtoby-nikto-ne-uznal-chto-eto-bot-fichi-v-telegram-business)

### dev.to / Medium / IndieHackers
- [dev.to btechnik — OpenClaw + Claude personal AI](https://dev.to/btechnik/i-built-a-personal-ai-assistant-with-a-telegram-bot-using-openclaw-heres-how-2am3)
- [dev.to onin — One OpenClaw gateway, many isolated assistants](https://dev.to/onin/one-openclaw-gateway-multiple-isolated-ai-assistants-one-telegram-bot-per-worker-3k97)
- [dev.to k_b_ — "Remembers everything, knows nothing about you"](https://dev.to/k_b_ffab23f94d5978f17ea53/i-built-a-telegram-bot-that-remembers-everything-but-knows-nothing-about-you-n95)
- [dev.to shellzy — paid channel management bot](https://dev.to/shellzy/i-got-tired-of-manually-managing-my-paid-telegram-channel-so-i-built-a-bot-4leg)
- [Medium stellaray — Upwork jobs alert bot](https://stellaray777.medium.com/how-i-built-a-telegram-bot-to-catch-upwork-jobs-before-anyone-else-53659e1d3934)
- [IndieHackers — All-in-one Telegram bot](https://www.indiehackers.com/post/all-in-one-telegram-bot-from-simple-idea-to-advanced-telegram-bot-for-monitoring-your-web-apps-and-more-2b40022f58)
- [IndieHackers — ExpenseBot for solo freelancers](https://www.indiehackers.com/post/expensebot-track-business-expenses-via-telegram-0020c6897f)

### OSS reference implementations
- [github.com/AbhiTheModder/tgbot-business-ai](https://github.com/AbhiTheModder/tgbot-business-ai)
- [github.com/MahdyarEn/telegram-business](https://github.com/MahdyarEn/telegram-business)
- [github.com/7azmi/Freddy](https://github.com/7azmi/Freddy)
- [github.com/arlanrakh/talk-to-girlfriend-ai](https://github.com/arlanrakh/talk-to-girlfriend-ai)

### Tooling docs / community pain
- [community.n8n.io thread on Business send](https://community.n8n.io/t/send-telegram-business-msg-in-business-mode/89521)
- [n8n issue #14009 — business_connection_id native support](https://github.com/n8n-io/n8n/issues/14009)
- [grammY business docs](https://grammy.dev/advanced/business)
- [aiogram BusinessConnection docs](https://docs.aiogram.dev/en/latest/api/types/business_connection.html)
- [Telegram Bot API — business section](https://core.telegram.org/api/business)

---

*Caveat.* Reddit, Twitter/X, ProductHunt, and Habr comment threads were partially 403-blocked during research; quotes from Russian sources are paraphrased faithfully from Google snippets unless explicitly quoted. Russian-language CIS sources dominate this corpus ~10:1 — practical implication: a bilingual RU+EN launch hits real demand 3–5× faster than EN-only.

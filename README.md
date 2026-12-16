<h1 align="center">Pankaj Kumar Verma</h1>
<p align="center">Full-stack &amp; Mobile Software Engineer &nbsp;·&nbsp; India &nbsp;·&nbsp; Open to new roles</p>

<p align="center">
  <a href="https://linkedin.com/in/pankaj-kumar-verma-428a8a202">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:patel.dp2024@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

I build products end to end: React Native apps, multi-tenant web platforms, and the Node.js and Python services behind them. Over nearly four years at Better Software (Jalan Technologies) I shipped **eight client products** and merged **390+ pull requests**, usually taking things from an empty repository to a live release: designing the data model, shipping the API, building the client and owning the deploy.

Lately a lot of that work has been **production GenAI**: agents, semantic search, LLM scoring and video analysis.

## Highlights

**Recco, an AI career & talent platform** (mobile, web and API)

- **AI**: an OpenAI ReAct agent with Langfuse prompt management that turns a résumé, a LinkedIn profile and conversation into a structured career profile; an LLM job-match score with linked evidence; a Gemini 2.5 Flash worker that gives feedback on video pitches.
- **Search**: semantic candidate search on OpenAI embeddings and MongoDB Atlas Vector Search with LLM query understanding and reranking, kept fresh by an event-driven BullMQ + Redis indexing pipeline with deduplication and a dead-letter queue.
- **Payments**: a coach marketplace on Stripe Connect with destination charges, a platform fee, and settlement driven by signature-verified webhooks.
- **Security**: an ownership-enforcement pass closing IDOR gaps across 6+ route groups, Cloudflare Turnstile on OTP flows, and rate limits on SMS invites.
- **Mobile**: owned the React Native app (0.64 → 0.75, Java → Kotlin, 100+ screens) and its CI/CD with GitHub Actions and Fastlane.

**Also shipped**

- **Operate**: AI incident investigation, with proactive error monitoring from AWS CloudWatch via SNS (Python, Flask, React).
- **Pinch**: staff management over WhatsApp, migrated from Twilio to the Meta WhatsApp Cloud API, with a task engine and a React Native crew app.
- **Artica**: a human-in-the-loop task platform and a GPT-4 Turbo product recommender.
- **Sunlead**, **Kizuna Care** and **My Solar RX**: direct-mail SaaS, a caregiver marketplace and solar monitoring (incl. a React Native 0.77 → 0.85 New Architecture upgrade).

## Side projects

- **react-native-durable-queue**: a durable job queue for React Native with a C++ core over JSI and SQLite (retries with backoff, dead-lettering, leases, idempotency keys).
- **Cupcat**: SaaS for recording and editing product walkthrough videos, with faster-whisper transcription, AI review drafts, and Stripe + Razorpay billing on an idempotent ledger.
- **Unified Inbox + AI Assist**: WhatsApp, Instagram, LinkedIn and email in one inbox, with AI replies from a FAQ knowledge base and voice-note transcription.
- **NCR Offline Nav**: offline Android navigation with Valhalla routing as a C++ TurboModule and MapLibre maps.

## Tech I reach for

- **Languages**: TypeScript · JavaScript · Python · Kotlin · Swift · C++ · SQL
- **Frontend & mobile**: React · Next.js · Astro · Tailwind · React Native (New Architecture, JSI, TurboModules) · Expo
- **Backend**: Node.js · Express · Fastify · Flask · FastAPI · BullMQ · Celery
- **Data**: MongoDB (Atlas Vector Search) · PostgreSQL · MySQL · Redis · Supabase
- **GenAI**: OpenAI · Gemini · ReAct agents · tool calling · RAG · vector search · Langfuse
- **Cloud & DevOps**: AWS · Docker · Kubernetes · GitHub Actions · Fastlane · Cloudflare
- **Integrations**: Stripe Connect · Twilio · WhatsApp Cloud API · SendGrid · OneSignal · Firebase · Mixpanel

## Open source

- [automated-ai-code-review](https://github.com/Patel-world/automated-ai-code-review): a GitHub Action that runs AI-assisted review on pull requests.
- [html_to_quill_delta](https://github.com/Patel-world/html_to_quill_delta): a Python library converting HTML into Quill Delta rich text.
- Upstream fixes to React Native libraries used in production: react-native-fast-image, react-native-video, react-native-image-picker, rollbar-react-native.

## Elsewhere

B.Tech in Computer Science (BBDNIIT, Lucknow, 8.04 CGPA) · Triplebyte Certified Engineer.

Most of what I build lives in private repositories, so the graph below is only part of the picture. I'm **open to full-stack, mobile and AI engineering roles** (remote or on-site) and can join immediately. Happy to walk through the architecture of anything above, so get in touch.

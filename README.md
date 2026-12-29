# Dharaksh Kataria

I'm a B.Tech Computer Science student at SRM Institute of Science and Technology in Chennai. I build web products and applied AI systems, with a focus on making their decisions inspectable and their results reproducible.

[Recruiter portfolio](https://dharaksh-kataria-site.vercel.app/profile.html) · [Full portfolio](https://dharaksh-kataria-site.vercel.app/) · [Email](mailto:dharaksh2807@gmail.com)

## Selected work

### SRM Smart Study Hub · Live product

I built an offline-first study workspace that brings course notes, past papers, exam-topic analysis and revision tools into one place. I developed the modular JavaScript interface and service-worker caching, and integrated Firebase and Drive for cloud-backed features.

The live catalogue lists **67 subjects across six semesters**, with coverage varying by subject. From **2 October to 10 November 2026**, my GA4 dashboard recorded **802 active users** and **7,853 events** (owner-reported). [Live site](https://www.srmedu.in/) · [Public showcase](https://github.com/dharaksh2807-svg/SRMedu)

### Custodian · IIT Madras SHAASTRA 2027 × FedEx SMART Center

I led software development for Team Vibe’s Level 2 submission. Custodian investigates abnormal data-platform signals, ties a proposed diagnosis to observed evidence and prepares a remediation package for human review. Source systems are read-only and approval records a decision without executing a change.

In a **28 December 2026** hosted synthetic incident, Custodian diagnosed a warehouse-loader quorum mismatch and proposed correcting the producer quorum from **1 to 3**. The recorded investigation took **5.543 seconds** and the package remained pending review. [Hosted app](https://custodian-production-aa92298d.up.railway.app/) · [Source and evidence](https://github.com/dharaksh2807-svg/custodian/blob/main/submission/evidence/reliability-sprint/README.md)

### MediBridge · Synthetic-data hackathon prototype

I developed a medicine supply planning prototype that forecasts stockout and expiry risk, then helps operators compare redistribution and procurement options. Deterministic inventory and planning logic drives the workflow. Optional AI explanations are advisory. The **9 December 2026** submission verification recorded HTTP **403** for attempted evaluator writes. [Public evaluator demo](https://medibridge-theta-eight.vercel.app/) · [Submission and verification](https://github.com/dharaksh2807-svg/medicbridge)

### ProjectMatch · Live demo

I built a student team-formation app with a deterministic five-factor compatibility score, role discovery and hackathon listings. The matching engine weighs skills, availability, interests, experience and reputation. [Live demo](https://projectmatch-phi.vercel.app/) · [Matching implementation](https://github.com/dharaksh2807-svg/projectmatch/blob/main/src/lib/matching.ts)

## Research

### KV-cache retention for long-context inference · Team Autonomos

I contributed to experiments on record-aware KV-cache retention with Qwen2.5-1.5B. In the **31 October 2026** report, one 60-question synthetic cohort measured **80.0% recall at 7.11 MiB of retained KV**, versus **83.3% at 42.53 MiB** with the full cache. The compressed policy failed the predefined consistency check across query types. Retained KV bytes measure cache payload, and peak device memory was unverified. [Research report](https://github.com/dharaksh2807-svg/iitB/blob/main/PHASE3_RESEARCH_REPORT.md) · [Case study](https://dharaksh-kataria-site.vercel.app/projects/kv.html)

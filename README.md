# Resurrection-of-Apps

# Mobile App Revival Lab

A documented engineering workflow and case-study repository demonstrating how broken, abandoned, or fragmented applications can be diagnosed, adapted, and restored to full working order directly on an Android smartphone using **F-Droid** and **AndCode** (mobile-native AI coding agent workflows)—without relying on a traditional desktop IDE.

## What Makes This Workflow Distinct

- **Prototype-to-Standalone Reconstruction:** Rebuilding functional software directly from prototype code or APK-derived source structures rather than starting from scratch or relying on fragile live cloud sandboxes.
- **Zero-Dependency on Live Replit Instances:** Restoring and running projects independently without keeping an original live Replit deployment alive or tied to a single hosted runtime.
- **Mobile-Native Execution:** Performing diagnosis, structural edits, and testing directly on Android using F-Droid and AndCode without a desktop IDE.
  
## Core Capabilities Demonstrated

- **Root-Cause Failure Diagnosis:** Isolating structural breaks, unbundled assets, deprecated dependencies, missing DOM hooks, and dead external endpoints.
- **Mobile-Native Code Adaptation:** Refactoring and unifying multi-file web/hybrid applications directly in a constrained mobile environment using AndCode.
- **Resilient Fallback Architecture:** Replacing dead or fragile external dependencies with self-contained configurations, offline fallbacks, and Bring-Your-Own-Key (BYOK) integrations.
- **End-to-End Verification on Device:** Validating UI rendering, media playback (`MP4` / `HLS`), search, and local storage persistence directly on Android.

## Repository Structure

- [`METHODOLOGY.md`](METHODOLOGY.md) — Step-by-step framework for diagnosing and reviving stalled apps on mobile.
- [`case-studies/chole-cholochitro.md`](case-studies/chole-cholochitro.md) — Full revival breakdown of **Chole CholoChitro**, transforming a broken HTML export into a self-contained, active streaming web app.
  
## Phase 1.5: Platform Decoupling & Prototype Triage
1. **Isolate Prototype Logic:** Separate usable application logic, UI structure, and core flows from environment-specific scaffolding or abandoned prototype artifacts.
2. **Eliminate Live Sandbox Dependencies:** Identify references or workflows tied to an active Replit instance or external runtime so the rebuilt project can run independently.
   
## Toolchain

- **F-Droid** — Open-source Android package ecosystem
- **AndCode** — Native mobile AI coding agent interface
- **Android Local Browser / Local Server** — On-device testing and verification

Before

<img width="1080" height="2400" alt="1000136310" src="https://github.com/user-attachments/assets/a57b03cc-9b31-4575-98e8-dbe8a04e2279" />

&

After

<img width="1080" height="2400" alt="1000136311" src="https://github.com/user-attachments/assets/20b1b189-8e7b-4322-9c98-4be191a96592" />


Link---

https://aesthetic-croissant-a3ca8a.netlify.app/

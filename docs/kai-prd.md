# Kai – Personal AI Resource Aggregator (MVP)

### TL;DR

Kai is a personal AI resource aggregator designed to automatically collect, categorize, and surface digital resources (articles, links, notes, PDFs) from various sources, all in one place. The MVP empowers knowledge workers, researchers, and lifelong learners to organize information seamlessly and sync with tools like Obsidian. Key features include smart ingestion, topic grouping, powerful search, and export—targeted at overburdened users drowning in content.

---

## Goals

### Business Goals

* Achieve 100 active users within the first month post-launch.

* Maintain a Net Promoter Score (NPS) of 50+ among MVP users.

* Drive a 30% trial-to-paid conversion rate within the MVP pilot group.

* Demonstrate integration capability with at least one popular knowledge management app (Obsidian).

* Collect actionable product feedback from at least 80% of pilot users.

### User Goals

* Effortlessly capture and consolidate resources from multiple channels (web, email, manual).

* Retrieve saved information rapidly using AI-powered semantic search.

* Reduce time spent searching, tagging, and sorting resources manually.

* Organize content into relevant themes or projects with minimal setup.

* Sync or export organized resources to their primary knowledge workflow (Obsidian).

### Non-Goals

* Multi-user or team-based collaboration features (single-user only).

* Visual analytics or dashboarding of resource data.

* Native mobile applications (web-based MVP focus).

---

## User Stories

**Persona 1: Knowledge Worker/Researcher**

* As a knowledge worker, I want to save resources from email, web, and notes all in one place, so that I don’t lose track of useful information.

* As a researcher, I want Kai to automatically group related resources, so that I can easily find material by topic.

* As a user, I want to retrieve resources using natural language queries, so that I can quickly find what I need without browsing.

* As a user, I want to export resources to my Obsidian vault, so that my knowledge base stays up to date.

**Persona 2: Lifelong Learner/Curious Generalist**

* As a learner, I want to add web clippings to Kai with one click, so that I can save interesting reading for later.

* As a user, I want Kai to automatically remove duplicates, so that my collection stays tidy.

* As a user, I want to search my resources by theme or project, so that I can focus on specific interests.

---

## Functional Requirements

* **Resource Collection & Ingestion** (Priority: High)

  * *Quick Add Button:* Users can rapidly add resources via browser extension or web UI.

    * Acceptance: Users can add at least 3 types (URL, file, snippet) in ≤ 3 clicks.

  * *Email Forwarding:* Ingest emailed resources by forwarding to a unique address.

    * Acceptance: Emails sent to unique address appear as new resources within 2 minutes.

  * *API Integration for Web Clipping:* Connect to common web clippers for direct save.

    * Acceptance: Clip from browser auto-populates resource entry in Kai.

* **Organization & Contextualization** (Priority: High)

  * *AI Topic Grouping:* Automatically categorize resources by theme.

    * Acceptance: >80% of new resources sorted into an appropriate group by default.

  * *Manual Tagging & Editing:* Simple interface for users to tweak tags/groups/notes.

    * Acceptance: All fields editable inline, with autosave.

* **Search & Retrieval** (Priority: High)

  * *Semantic Search:* Search by keyword, phrase, or question; fuzzy matching.

    * Acceptance: Query returns relevant results (recall and precision benchmarks set).

  * *Filter by Source/Type:* Filter resources by origin, type, or date.

    * Acceptance: User applies filters and sees correct subset within 1 second.

* **Integration & Export** (Priority: Medium)

  * *Obsidian Export:* Mapping resources to markdown, sync to user’s vault.

    * Acceptance: User triggers export to vault; all recent resources appear in designated location.

  * *CSV/Markdown Download:* Manual exports for backup/offline use.

    * Acceptance: Resource data fully exported on demand.

* **Automation & Maintenance** (Priority: Medium)

  * *De-duplication Engine:* Detect and merge duplicate resources.

    * Acceptance: System prompts user or auto-merges when duplicates detected.

  * *Unreachable/Missing Resource Detection:* Flag dead links.

    * Acceptance: Broken links give clear UI indication.

---

## User Experience

**Entry Point & First-Time User Experience**

* Users discover Kai via a landing page or invite link.

* Homepage highlights core value with a short explainer and call-to-action.

* Sign up with email and password; option to connect with Obsidian account.

* Guided onboarding walkthrough shows:

  * How to add a resource manually

  * How to set up browser extension or email forward

  * How resources will be grouped and found

**Core Experience**

* **Step 1:** Add resources

  * User clicks “Add” and pastes a link, drag-and-drops a file, or forwards an email.

  * Minimal setup, clear feedback (“Added!”) for each type, with undo for errors.

  * Auto-grouping takes effect on save.

* **Step 2:** View library

  * User lands in a chronological or grouped resource list.

  * Resources display title, snippet, source, and tags.

  * Click into a resource for full preview, notes field, and manual tag edit.

* **Step 3:** Search and retrieve

  * User types a query or selects filters (source/type/date).

  * Search suggestions and instant results update as user types.

* **Step 4:** Organize or export

  * User chooses resources to move, edit tags, or trigger export to Obsidian or download archive.

**Advanced Features & Edge Cases**

* Power-users can automate ingestion (e.g., auto-forward rules from Gmail).

* Manual override if AI grouping misclassifies a resource.

* For duplicate items, prompt merges without losing unique metadata.

* Error feedback for failed ingestions (e.g., file too large, broken link).

* If connection to Obsidian fails, suggest troubleshooting or offline export.

**UI/UX Highlights**

* Accessible color palette and font choices for all vision levels.

* Responsive layout for desktop and tablet use.

* Snackbars/toasts for operation feedback (success, error).

* Consistent “add” and “search” actions always available in navigation.

* Simple, one-column resource feed for easy scanning—minimal clutter.

---

## Narrative

Maya, a busy product manager, spends her days reading articles, scanning newsletters, and jotting down inspiration from meetings and podcasts. Despite her best intentions, she ends up with a scattered collection of bookmarks, PDFs, web clippings, and email forwards—making it nearly impossible to recall that one perfect resource during her next project kickoff.

With Kai, Maya centralizes her information: a web clipper lets her save an article in one click, email forwards from newsletters are automatically added, and relevant files are easily uploaded. Kai’s AI auto-groups everything by theme, letting her quickly filter resources related to “voice of customer” or “market research.” When it’s time to update her project notes in Obsidian, a single export syncs her curated resources so nothing valuable falls through the cracks.

The result: Maya wastes less time searching, always finds what she needs, and feels more prepared and less overwhelmed. Kai quietly works in the background, turning information chaos into actionable insight, giving users confidence that their knowledge is all in one place without the usual hassle. The business benefits from delighted trial users quickly converting to paid plans and providing high-leverage feedback for further product evolution.

---

## Success Metrics

### User-Centric Metrics

* Weekly and daily active user count

* User satisfaction (NPS, CSAT)

* Resource retrieval speed (goal: <10 seconds for 90% of searches)

* % of users who add >5 resources in first week

### Business Metrics

* Free-to-paid conversion rate (target 30%)

* Churn rate of MVP users (target <10%/month)

* Number of Obsidian exports per user per month

### Technical Metrics

* Service uptime (target: 99.5%+)

* Error rate on resource ingestion (target: <2%)

* Average response time for search queries (target: <1 second)

### Tracking Plan

* Resource added (all sources and types)

* Resource search initiated/completed

* Export initiated (Obsidian, CSV/Markdown)

* Group/tag edit activity

* Duplicate merge activity

* Onboarding completion

* Error/failure events (per type)

---

## Technical Considerations

### Technical Needs

* **APIs:** RESTful endpoints for resource cloning, querying, and export.

* **Data Model:** Flexible, schema-per-resource (title, content, metadata, source, tags).

* **Front-End:** Responsive web app for resource management and search.

* **Back-End:** Handles ingestion, AI-powered categorization, deduplication, and export queue.

### Integration Points

* Browser extension and/or web clipper for resource ingestion.

* Email forwarding ingestion mailbox (custom subdomain support).

* Obsidian sync (export in markdown format, support for vault folders).

### Data Storage & Privacy

* Encrypted-at-rest storage of user content and metadata.

* Regular backups and retention policy.

* Compliance with GDPR for any user data processed.

* No third-party sharing of resource data.

### Scalability & Performance

* Anticipate up to 1,000 pilot users, 10,000 resources each.

* Indexing and caching for fast search and grouping.

* Elastic backend, scalable queues for ingestion, export.

### Potential Challenges

* Email parsing robustness (handling MIME types, attachments).

* Ensuring AI grouping is accurate out-of-the-box.

* Authentication and data isolation for single-user accounts.

* Handling various resource types (file size/format edge cases).

* Secure handling of exports and API keys (Obsidian sync permissions).

---

## Milestones & Sequencing

### Project Estimate

* Medium: 2–4 weeks for MVP web app, core integrations, and export.

### Team Size & Composition

* Small Team: 2 total people

  * 1 Full-Stack Engineer (back-end, front-end, integrations)

  * 1 Product/Design Generalist (UX/UI, onboarding, QA, feedback)

### Suggested Phases

**1. Design & Core Infra (3–5 days)**

* Deliverables: Wireframes (Product/Design), base data models/APIs (Engineering)

* Dependencies: None

**2. Resource Ingestion and Grouping (5–7 days)**

* Deliverables: Add resource UI, basic email and browser ingestion, AI topic grouping

* Dependencies: Core Infra

**3. Search, Retrieval, and Manual Org (3–5 days)**

* Deliverables: Semantic search, filters, tagging/editing, UI polish

* Dependencies: Phase 2

**4. Obsidian Export & Advanced Features (3–5 days)**

* Deliverables: Obsidian export, de-duplication, error/edge case handling

* Dependencies: Phase 3

**5. Testing, Feedback, and Launch (3–5 days)**

* Deliverables: Full pilot test, bugfixes, small onboarding improvements, success metric implementation

* Dependencies: All previous phases

*Post-MVP Roadmap:*

* Visualization/dashboard of resource insights

* More data sources (cloud drives, Slack, RSS)

* Team/multi-user features

* Native mobile/desktop apps

---
# GOAP Strategic Action Plan: Personal Knowledge Management System (Kai)

## Executive Summary

**Project Vision**: Build a comprehensive "backup brain" that aggregates personal data from multiple platforms into a unified, searchable, local-first knowledge base that surfaces insights contextually with zero behavior change required from users.

**Core Problem**: "I know I bookmarked something somewhere but can't find it" - scattered personal data across LinkedIn saves, GitHub stars, Substack subscriptions, Amazon wish lists, YouTube playlists, PDFs, and browsing history.

**Unique Value Proposition**: Unlike Recall (web-only summaries), Obsidian (manual organization), or ReadWise (highlights-focused), Kai creates a **cross-platform data corpus** enabling better personalization and discovery than any individual service.

---

## GOAP State Space Analysis

### Current State (S₀)
```
{
  data_centralized: false,
  sources_connected: 0,
  search_capability: "manual",
  knowledge_accessible: "fragmented",
  user_behavior_change: "required",
  semantic_search: false,
  knowledge_graph: false,
  obsidian_integration: false
}
```

### Goal State (S_goal)
```
{
  data_centralized: true,
  sources_connected: 7,  // MVP: GitHub, LinkedIn, YouTube, Substack, Amazon, PDFs, Goodreads
  search_capability: "semantic+contextual",
  knowledge_accessible: "unified",
  user_behavior_change: "none",
  semantic_search: true,
  knowledge_graph: true,
  obsidian_integration: true
}
```

### Gap Analysis
- **Data Integration**: Need 7 source connectors (0 → 7)
- **Search Evolution**: Manual → Semantic + Contextual
- **Architecture**: None → Local-first with vector DB
- **User Experience**: Fragmented → Unified with zero friction

---

## GOAP Action Definitions

### Phase 1: Foundation (Weeks 1-4)

**Action 1.1: Setup Development Environment**
- Preconditions: {project_initialized: false}
- Effects: {dev_env_ready: true, getgather_installed: true, obsidian_vault_created: true}
- Tools: [GetGather MCP, Obsidian, Docker, Git]
- Execution: Code (deterministic setup)
- Cost: 1
- Estimated Time: 3 days

**Action 1.2: Implement GetGather Integration**
- Preconditions: {dev_env_ready: true}
- Effects: {getgather_configured: true, local_api_running: true}
- Tools: [Docker, GetGather MCP, Python]
- Execution: Code + Configuration
- Cost: 2
- Estimated Time: 5 days

**Action 1.3: Build First Data Connector (Goodreads)**
- Preconditions: {getgather_configured: true}
- Effects: {goodreads_connected: true, test_data_available: true}
- Tools: [GetGather MCP, API credentials]
- Execution: Hybrid (code + testing)
- Cost: 3
- Estimated Time: 4 days
- Validation: Successfully retrieve reading list

**Action 1.4: Create Markdown Export Pipeline**
- Preconditions: {test_data_available: true}
- Effects: {markdown_pipeline: true, obsidian_compatible: true}
- Tools: [Python, Jinja2 templates]
- Execution: Code
- Cost: 2
- Estimated Time: 3 days

### Phase 2: Core Data Sources (Weeks 5-10)

**Action 2.1: Implement GitHub Stars Connector**
- Preconditions: {markdown_pipeline: true}
- Effects: {github_connected: true, source_count: 2}
- Tools: [GitHub API, GetGather MCP]
- Execution: Code
- Cost: 3
- Estimated Time: 5 days
- Rate Limits: GitHub API - 5000 requests/hour

**Action 2.2: Build YouTube Playlists Connector**
- Preconditions: {markdown_pipeline: true}
- Effects: {youtube_connected: true, source_count: 3}
- Tools: [YouTube Data API v3]
- Execution: Code
- Cost: 3
- Estimated Time: 5 days
- API Approval: Required, may take 1-2 weeks

**Action 2.3: Develop LinkedIn Saves Scraper**
- Preconditions: {markdown_pipeline: true, stealth_techniques_implemented: true}
- Effects: {linkedin_connected: true, source_count: 4}
- Tools: [Playwright MCP, Nodriver, Browser automation]
- Execution: Hybrid (stealth + scraping)
- Cost: 5
- Estimated Time: 10 days
- Risks: HIGH - Bot detection, account ban
- Mitigation: Rate limiting (80 profiles/hour), human behavior simulation

**Action 2.4: Create Substack Subscriptions Scraper**
- Preconditions: {markdown_pipeline: true, stealth_techniques_implemented: true}
- Effects: {substack_connected: true, source_count: 5}
- Tools: [Playwright MCP, Browser automation]
- Execution: Hybrid
- Cost: 4
- Estimated Time: 7 days

**Action 2.5: Build Amazon Wish List Scraper**
- Preconditions: {markdown_pipeline: true, stealth_techniques_implemented: true}
- Effects: {amazon_connected: true, source_count: 6}
- Tools: [Playwright MCP, Puppeteer Real Browser]
- Execution: Hybrid
- Cost: 4
- Estimated Time: 7 days
- Risks: MEDIUM - Anti-bot measures

**Action 2.6: Implement PDF Indexing**
- Preconditions: {markdown_pipeline: true}
- Effects: {pdf_indexed: true, source_count: 7}
- Tools: [PyPDF2, pdfplumber, OCR for scanned PDFs]
- Execution: Code
- Cost: 4
- Estimated Time: 8 days
- Challenge: Hundreds of existing PDFs to process

### Phase 3: Obsidian Integration (Weeks 11-13)

**Action 3.1: Design Obsidian Folder Structure**
- Preconditions: {source_count: >= 5}
- Effects: {obsidian_structure_defined: true}
- Tools: [Obsidian]
- Execution: LLM + Manual design
- Cost: 2
- Estimated Time: 2 days
- Structure: `/sources/github/`, `/sources/linkedin/`, `/topics/`, `/daily-notes/`

**Action 3.2: Build Metadata Extraction System**
- Preconditions: {obsidian_structure_defined: true}
- Effects: {metadata_extracted: true, tags_generated: true}
- Tools: [Python, YAML frontmatter, LLM for tag generation]
- Execution: Hybrid
- Cost: 3
- Estimated Time: 5 days
- Metadata: Tags, categories, timestamps, source attribution, URLs

**Action 3.3: Create Sync Workflow**
- Preconditions: {metadata_extracted: true, source_count: >= 5}
- Effects: {auto_sync_enabled: true, obsidian_updated: true}
- Tools: [Cron jobs, File watchers, Obsidian sync]
- Execution: Code
- Cost: 3
- Estimated Time: 5 days

### Phase 4: Search & Discovery (Weeks 14-18)

**Action 4.1: Implement Local Vector Database**
- Preconditions: {obsidian_updated: true, source_count: >= 5}
- Effects: {vector_db_ready: true, embeddings_generated: true}
- Tools: [Qdrant (local), Ollama, LLaMA 3 embeddings]
- Execution: Code
- Cost: 4
- Estimated Time: 8 days
- Architecture: Local-first for privacy

**Action 4.2: Build Semantic Search Interface**
- Preconditions: {vector_db_ready: true}
- Effects: {semantic_search_enabled: true}
- Tools: [RAG pipeline, Ollama, Vector DB]
- Execution: Code
- Cost: 4
- Estimated Time: 7 days
- Capability: Natural language queries across all sources

**Action 4.3: Create Cross-Platform Query System**
- Preconditions: {semantic_search_enabled: true}
- Effects: {cross_platform_queries: true}
- Tools: [Search API, Query parser]
- Execution: Code
- Cost: 3
- Estimated Time: 5 days
- Example: "AI agents content I saved last month" searches across all sources

**Action 4.4: Implement Topic Clustering**
- Preconditions: {vector_db_ready: true, source_count: >= 5}
- Effects: {topics_grouped: true, auto_categorization: true}
- Tools: [Clustering algorithms, LLM for labeling]
- Execution: Hybrid
- Cost: 4
- Estimated Time: 6 days

### Phase 5: Knowledge Graph (Weeks 19-22)

**Action 5.1: Build Knowledge Graph Schema**
- Preconditions: {topics_grouped: true, metadata_extracted: true}
- Effects: {kg_schema_defined: true}
- Tools: [Neo4j or local graph DB, Schema design]
- Execution: LLM + Code
- Cost: 3
- Estimated Time: 5 days
- Entities: People, Topics, Resources, Concepts

**Action 5.2: Extract Entities and Relations**
- Preconditions: {kg_schema_defined: true, vector_db_ready: true}
- Effects: {entities_extracted: true, relations_mapped: true}
- Tools: [LangChain LLM Graph Transformer, Llama3]
- Execution: Hybrid
- Cost: 5
- Estimated Time: 10 days
- Challenge: Document chunking and subgraph merging

**Action 5.3: Build Graph Visualization**
- Preconditions: {relations_mapped: true}
- Effects: {graph_visualized: true, interactive_exploration: true}
- Tools: [Pyvis, Cytoscape.js, Obsidian Graph View]
- Execution: Code
- Cost: 4
- Estimated Time: 7 days

### Phase 6: UX & Smart Features (Weeks 23-26)

**Action 6.1: Implement Context-Aware Surfacing**
- Preconditions: {semantic_search_enabled: true, topics_grouped: true}
- Effects: {smart_surfacing: true, contextual_recommendations: true}
- Tools: [LLM, User context tracking, Recommendation engine]
- Execution: Hybrid
- Cost: 5
- Estimated Time: 9 days
- Feature: "While researching X, here's related content you saved"

**Action 6.2: Create Memory Resurfacing System**
- Preconditions: {smart_surfacing: true, graph_visualized: true}
- Effects: {automated_resurfacing: true, spaced_repetition: true}
- Tools: [Scheduling algorithms, Notification system]
- Execution: Code
- Cost: 4
- Estimated Time: 6 days
- Pattern: Surface high-value content at optimal intervals

**Action 6.3: Build Obsidian Plugin**
- Preconditions: {cross_platform_queries: true, smart_surfacing: true}
- Effects: {obsidian_plugin_released: true, seamless_ux: true}
- Tools: [TypeScript, Obsidian Plugin API]
- Execution: Code
- Cost: 5
- Estimated Time: 10 days

**Action 6.4: Zero-Friction Capture Enhancement**
- Preconditions: {obsidian_plugin_released: true}
- Effects: {capture_friction_eliminated: true, current_habits_preserved: true}
- Tools: [Browser extensions, Mobile apps, API webhooks]
- Execution: Code
- Cost: 3
- Estimated Time: 5 days

---

## GOAP Plan Optimization

### Critical Path (Minimum Viable Product - 14 weeks)
1. Setup Development Environment (3 days)
2. Implement GetGather Integration (5 days)
3. Build 5 Core Data Connectors (GitHub, Goodreads, YouTube, PDFs, LinkedIn) (40 days)
4. Create Markdown Export Pipeline (3 days)
5. Design Obsidian Structure & Sync (7 days)
6. Implement Basic Semantic Search (15 days)
7. Build Simple Query Interface (5 days)

**Total MVP Time: ~14 weeks (78 days)**

### Parallel Execution Opportunities
- **Week 5-10**: Build data connectors in parallel (3-4 simultaneously with different agents)
- **Week 11-13**: Obsidian integration can overlap with final connector development
- **Week 14-18**: Search development parallel to knowledge graph schema design

### Cost Analysis
- **Total Action Cost**: 93 units
- **Optimized Path Cost**: 45 units (parallel execution)
- **Efficiency Gain**: 52% reduction through GOAP planning

---

## Risk Analysis & Mitigation

### HIGH RISK

**Risk 1: LinkedIn Account Ban**
- Probability: 40%
- Impact: Critical (main differentiator vs competitors)
- Mitigation:
  - Implement strict rate limiting (80 profiles/hour max)
  - Use Nodriver for undetectable automation
  - Rotate user agents and timing patterns
  - Test with burner account first
  - Fallback: Manual CSV export option

**Risk 2: API Approval Delays (YouTube)**
- Probability: 60%
- Impact: Medium (blocks timeline)
- Mitigation:
  - Apply for API access in Week 1
  - Use public playlist scraping as fallback
  - Design connector abstraction for easy swap

### MEDIUM RISK

**Risk 3: Scraping Detection (Amazon, Substack)**
- Probability: 30%
- Impact: Medium (reduces source coverage)
- Mitigation:
  - Puppeteer Real Browser for anti-detection
  - CAPTCHA solving integration (2Captcha/AntiCaptcha)
  - Human-like interaction patterns
  - Respect robots.txt and rate limits

**Risk 4: Vector DB Performance with Large Corpus**
- Probability: 25%
- Impact: Medium (UX degradation)
- Mitigation:
  - Incremental indexing strategy
  - Qdrant's built-in optimization
  - Chunking strategy tuning
  - Lazy loading for visualization

### LOW RISK

**Risk 5: PDF Processing Quality**
- Probability: 20%
- Impact: Low (can process manually)
- Mitigation:
  - Multi-library fallback (PyPDF2 → pdfplumber → OCR)
  - Manual review queue for failures
  - User-correctable metadata

**Risk 6: GetGather Development Stall**
- Probability: 15%
- Impact: Low (can fork or replace)
- Mitigation:
  - Open-source license allows forking
  - Modular connector design
  - Direct API integration fallback

---

## Success Metrics

### Primary Metrics (MVP Success)

1. **Data Coverage**
   - Target: 7 sources integrated (GitHub, LinkedIn, YouTube, Substack, Amazon, PDFs, Goodreads)
   - Measurement: Source connection status dashboard
   - Success Criteria: >= 5 sources working reliably

2. **Search Quality**
   - Target: 80% query satisfaction rate
   - Measurement: User feedback on search relevance
   - Success Criteria: Find desired content in < 3 queries

3. **Sync Reliability**
   - Target: 99% successful syncs
   - Measurement: Sync logs and error rates
   - Success Criteria: Daily automated sync with < 1% failures

4. **Zero Behavior Change**
   - Target: Users continue existing bookmarking habits
   - Measurement: No new tools or workflows required
   - Success Criteria: Passive data collection from existing accounts

### Secondary Metrics (Enhanced Value)

5. **Knowledge Discovery**
   - Target: 5+ unexpected connections per week
   - Measurement: User reports of valuable rediscoveries
   - Success Criteria: "I forgot I saved this!" moments

6. **Response Time**
   - Target: < 2 seconds for semantic search
   - Measurement: Query latency monitoring
   - Success Criteria: 95th percentile < 3 seconds

7. **Obsidian Integration**
   - Target: Seamless markdown export
   - Measurement: Manual verification of formatting
   - Success Criteria: No manual cleanup required

### Phase 2 Metrics (Advanced Features)

8. **Knowledge Graph Accuracy**
   - Target: 85% correct entity relationships
   - Measurement: Manual sampling and validation
   - Success Criteria: Meaningful relationship visualization

9. **Contextual Surfacing**
   - Target: 3+ relevant suggestions per research session
   - Measurement: Click-through rate on recommendations
   - Success Criteria: > 30% engagement rate

10. **System Performance**
    - Target: Support 10,000+ documents
    - Measurement: Database size and query performance
    - Success Criteria: Linear scaling to 100k documents

---

## Competitive Positioning

### Kai vs. Recall
- **Recall Strength**: Simple web content summarization, knowledge cards
- **Kai Advantage**: Multi-platform corpus (LinkedIn saves, GitHub stars, PDFs), local-first privacy, Obsidian integration
- **Differentiation**: Comprehensive personal data vs. web-only AI summaries

### Kai vs. Obsidian + Plugins
- **Obsidian Strength**: Flexible markdown system, extensive plugins, local-first
- **Kai Advantage**: Automated data ingestion (zero effort), cross-platform queries, unified search
- **Differentiation**: Active data collection vs. manual note-taking

### Kai vs. ReadWise
- **ReadWise Strength**: Polished highlighting workflow, spaced repetition
- **Kai Advantage**: Broader source coverage (not just articles), semantic search, knowledge graph
- **Differentiation**: Complete personal corpus vs. highlights-only

### Unique Value Proposition
**Kai is the only system that:**
1. Aggregates personal data from 7+ platforms automatically
2. Enables semantic search across your entire digital footprint
3. Maintains local-first privacy with Obsidian integration
4. Requires zero behavior change (works with existing bookmarking habits)
5. Creates a knowledge graph of your personal learning journey

---

## Technical Architecture Decisions

### Decision 1: Local-First vs. Cloud-Hybrid
**Chosen**: **Local-First with Optional Cloud Sync**

**Rationale**:
- Privacy-first approach for sensitive personal data
- No recurring costs for users
- Faster queries (no network latency)
- Works offline
- User owns their data
- Optional cloud backup via Obsidian Sync

**Trade-offs**:
- More complex setup for non-technical users
- No mobile app in MVP (Obsidian mobile provides access)
- Sync across devices requires Obsidian Sync or Git

### Decision 2: GetGather vs. Custom Scraping
**Chosen**: **GetGather MCP + Custom Scrapers**

**Rationale**:
- GetGather handles Goodreads and potential future sources
- MCP standard ensures compatibility with other tools
- Custom scrapers for LinkedIn, Amazon (no API/GetGather support)
- Modular design allows swapping implementations

**Implementation**:
```
/connectors
  /getgather
    - goodreads.py
  /custom
    - linkedin_scraper.py
    - amazon_scraper.py
    - substack_scraper.py
  /api
    - github.py
    - youtube.py
```

### Decision 3: Vector Database Selection
**Chosen**: **Qdrant (Local)**

**Rationale**:
- Open-source, runs locally
- Excellent performance for personal-scale corpus (< 100k documents)
- Built-in filtering and metadata support
- Easy Python integration
- Persistent storage

**Alternatives Considered**:
- Milvus: Too heavy for personal use
- PgVector: Requires PostgreSQL dependency
- Pinecone/Weaviate: Cloud-only, recurring costs

### Decision 4: LLM Strategy
**Chosen**: **Ollama + Local Models (LLaMA 3, Mistral)**

**Rationale**:
- Zero API costs
- Complete privacy (data never leaves machine)
- Fast inference on modern hardware
- Supports embeddings and text generation
- Easy to swap models

**Cloud Fallback**: Optional OpenAI/Anthropic API for users preferring speed over privacy

### Decision 5: Obsidian Plugin vs. Standalone App
**Chosen**: **Obsidian Plugin (Phase 1) → Standalone Option (Phase 2)**

**Rationale**:
- Leverage existing Obsidian ecosystem
- Users already use Obsidian for knowledge management
- Markdown-first approach
- Faster MVP development
- Future standalone app for non-Obsidian users

### Decision 6: Data Pipeline Architecture
**Chosen**: **Three-Stage Pipeline**

```
Stage 1: COLLECTION (JSON)
- Raw data from APIs/scrapers
- Stored in local SQLite database
- Preserves original structure

Stage 2: TRANSFORMATION (Markdown)
- Convert to Obsidian-compatible markdown
- Extract metadata (YAML frontmatter)
- Generate tags using LLM

Stage 3: VECTORIZATION (Embeddings)
- Generate embeddings via Ollama
- Store in Qdrant vector DB
- Enable semantic search
```

**Benefits**:
- Separation of concerns
- Easy to debug each stage
- Reprocessing without re-fetching
- Multiple output formats possible

---

## MVP Definition (Phase 1 - 14 weeks)

### Core Features

1. **Data Source Integration** (5/7 sources)
   - GitHub stars ✓
   - Goodreads ✓
   - YouTube playlists ✓
   - PDFs (local folder) ✓
   - LinkedIn saves ✓
   - Deferred: Amazon wish lists, Substack

2. **Obsidian Integration**
   - Automated markdown export with YAML frontmatter
   - Folder structure: `/sources/{platform}/{item}.md`
   - Daily sync workflow (cron job)
   - Tags and categories

3. **Basic Semantic Search**
   - Qdrant vector database (local)
   - Ollama embeddings (LLaMA 3)
   - Simple CLI query interface
   - Top 10 results with relevance scores

4. **Metadata Extraction**
   - Title, description, URL, timestamp
   - Auto-generated tags (LLM-assisted)
   - Source attribution
   - Save date tracking

5. **Data Pipeline**
   - JSON → Markdown → Vector DB
   - Incremental sync (only new items)
   - Error handling and retry logic
   - Sync status dashboard

### Out of Scope (Phase 2)

- Knowledge graph visualization
- Obsidian plugin (use manual sync)
- Context-aware surfacing
- Mobile apps
- Web interface
- Collaborative features
- Automated resurfacing
- Amazon/Substack scrapers

### Success Criteria

MVP is successful if:
1. User can query "articles about AI agents" and get results from GitHub, Goodreads, YouTube
2. Sync runs daily without manual intervention
3. New bookmarks appear in Obsidian within 24 hours
4. Search returns relevant results in < 3 seconds
5. Zero manual data entry required

---

## UX Principles

### Principle 1: Zero Behavior Change
**Implementation**:
- No new bookmarking tools
- Work with existing GitHub stars, LinkedIn saves, etc.
- Passive data collection via APIs/scrapers
- Background sync (invisible to user)

**Example**: User saves LinkedIn post normally → appears in Obsidian vault next day → searchable via semantic search

### Principle 2: Smart Content Surfacing
**Implementation**:
- Context detection: What is user currently researching?
- Related content suggestions based on:
  - Current Obsidian note open
  - Recent search queries
  - Active project tags
- Non-intrusive: Sidebar widget, not popup interruptions

**Example**: User edits note on "vector databases" → sidebar shows:
- GitHub stars related to embeddings
- YouTube videos on RAG architecture
- PDFs about semantic search

### Principle 3: Memory and Recall Workflows
**Implementation**:
- Spaced repetition for high-value content
- "On this day X years ago you saved..."
- Weekly digest of unvisited saved items
- Connection highlighting: "This relates to 3 other things you saved"

**Example**: Monday morning email:
- 5 items you saved but haven't revisited
- 3 connections between recent bookmarks
- 2 trending topics in your corpus

### Principle 4: Visual Knowledge Graph
**Implementation**:
- Interactive graph showing relationships
- Entities: People, topics, resources
- Edges: Mentions, relates to, saved same day
- Drill-down: Click node to see all related items

**Example**: Click "AI Agents" node → reveals:
- 15 GitHub repos
- 8 YouTube videos
- 3 PDFs
- 12 LinkedIn saves
- Connected topics: RAG, Embeddings, LangChain

### Principle 5: Minimize Tiny Steps That Compound
**Implementation**:
- Eliminate manual tagging (LLM auto-tags)
- No manual folder organization (auto-categorized)
- No manual export/import (automated sync)
- No manual search refinement (semantic understanding)

**Time Saved**: ~2 hours/week in organizing, tagging, searching

---

## Advanced Features (Phase 2)

### Feature 1: Persistent Vector Database with Hybrid Search
**Description**: Combine semantic search (vector) with keyword search (BM25)

**Implementation**:
- Qdrant hybrid search capabilities
- User query → both vector and keyword search
- Merge results with weighted scoring
- Relevance feedback loop

**Value**: 30% improvement in search accuracy

### Feature 2: Knowledge Graph with Visual Mapping
**Description**: Interactive graph showing all relationships in personal corpus

**Implementation**:
- Entity extraction: People, organizations, topics, concepts
- Relationship mapping: Mentions, cites, relates to
- Graph database: Neo4j or local graph structure
- Visualization: Obsidian graph view + custom web interface

**Value**: Discover non-obvious connections, identify knowledge gaps

### Feature 3: Agentic Workflows for Proactive Discovery
**Description**: AI agent monitors sources and surfaces relevant new content

**Implementation**:
- Agent monitors RSS feeds, Twitter lists, newsletter subscriptions
- Matches against user's interest graph
- Auto-saves relevant content
- Daily digest of discoveries

**Value**: Automated thought leader tracking, trend identification

### Feature 4: Social/Community Features
**Description**: Share curated collections with team or public

**Implementation**:
- Export collections as public markdown sites
- Team workspace with shared sources
- Collaborative tagging and annotations
- Privacy controls (public/private/team)

**Value**: Organizational knowledge management, editorial teams

### Feature 5: Smart Scheduling and Notification Timing
**Description**: Surface content at optimal times based on context and user patterns

**Implementation**:
- Learn user's research patterns (topics, times, frequency)
- Detect current context (active project, open notes)
- Schedule notifications at non-disruptive times
- Deliver relevant content "just in time"

**Value**: Reduce information overload, increase serendipity

---

## Organizational Use Cases

### Use Case 1: Editorial Team Monitoring
**Scenario**: Content team tracks industry sources across 10 platforms

**Implementation**:
- Shared Kai instance with team workspace
- Each member's bookmarks feed central corpus
- Weekly digest generated for Slack channel
- Topic trending analysis

**Value**: Reduce duplication, surface best content, identify trends early

### Use Case 2: Research Team Knowledge Sharing
**Scenario**: Academic lab members save papers, articles, data across platforms

**Implementation**:
- Team knowledge graph showing research connections
- Collaborative annotations
- Automatic bibliography generation
- Citation relationship mapping

**Value**: Faster literature reviews, identify research gaps, prevent duplication

### Use Case 3: Product Team Competitive Intelligence
**Scenario**: PM tracks competitor features, user feedback, market trends

**Implementation**:
- Auto-save LinkedIn posts from industry leaders
- GitHub stars of competitor repos
- Amazon reviews of similar products
- Unified search across all intel

**Value**: Comprehensive market view, pattern recognition, informed roadmap decisions

---

## Implementation Roadmap (GOAP-Optimized)

### Phase 1: MVP (Weeks 1-14)
**Goal State**: `{sources_connected: 5, semantic_search: true, obsidian_sync: true}`

**Milestones**:
- Week 2: GetGather + Goodreads working
- Week 4: GitHub + YouTube connectors done
- Week 8: LinkedIn scraper complete (highest risk)
- Week 10: PDF indexing functional
- Week 12: Semantic search operational
- Week 14: MVP demo ready

**Deliverables**:
- 5 source connectors
- Markdown export pipeline
- Qdrant vector DB with embeddings
- CLI search interface
- Sync automation

### Phase 2: Enhanced Search & Discovery (Weeks 15-22)
**Goal State**: `{knowledge_graph: true, smart_surfacing: true, topic_clustering: true}`

**Milestones**:
- Week 16: Topic clustering implemented
- Week 18: Knowledge graph schema complete
- Week 20: Entity extraction working
- Week 22: Graph visualization live

**Deliverables**:
- Knowledge graph database
- Interactive visualization
- Automated topic clustering
- Cross-platform query refinement

### Phase 3: UX & Plugin (Weeks 23-28)
**Goal State**: `{obsidian_plugin: true, context_surfacing: true, zero_friction: true}`

**Milestones**:
- Week 24: Context detection working
- Week 26: Obsidian plugin beta
- Week 28: Memory resurfacing system live

**Deliverables**:
- Obsidian plugin (TypeScript)
- Context-aware recommendations
- Spaced repetition system
- Browser extension for capture

### Phase 4: Advanced & Organizational (Weeks 29-36)
**Goal State**: `{team_features: true, agentic_discovery: true, social_sharing: true}`

**Milestones**:
- Week 30: Agentic discovery agent deployed
- Week 32: Team workspace functional
- Week 34: Public collection sharing
- Week 36: Full platform launch

**Deliverables**:
- Discovery agent
- Team collaboration features
- Public sharing capabilities
- API for third-party integrations

---

## GOAP Replanning Triggers

### Trigger 1: LinkedIn Scraper Fails (High Probability)
**Detection**: Account banned or detection rate > 30%

**Replanning**:
1. Immediate: Switch to burner account testing
2. Short-term: Implement manual CSV export option
3. Long-term: Explore LinkedIn Partner API path (12-month process)

**Updated Plan**: Remove LinkedIn from MVP, add to Phase 2 with manual fallback

### Trigger 2: API Approval Delay (Medium Probability)
**Detection**: YouTube API not approved after 2 weeks

**Replanning**:
1. Immediate: Implement public playlist scraping
2. Continue API application in parallel
3. Swap to API when approved

**Impact**: Minimal - scraping fallback ready

### Trigger 3: Vector DB Performance Issues (Low Probability)
**Detection**: Query time > 5 seconds for 10k documents

**Replanning**:
1. Optimize chunking strategy (reduce chunk overlap)
2. Implement result caching
3. Consider Milvus if Qdrant can't scale
4. Pre-compute common query embeddings

**Impact**: Medium - affects UX but solvable

### Trigger 4: GetGather Discontinued (Low Probability)
**Detection**: Repository archived or no updates for 6 months

**Replanning**:
1. Fork GetGather repository (MIT license)
2. Maintain custom fork
3. Migrate Goodreads connector to direct API integration
4. Continue development independently

**Impact**: Low - open-source allows continuity

### Trigger 5: Scope Creep or Timeline Slip
**Detection**: Behind schedule by > 2 weeks at any milestone

**Replanning**:
1. Re-evaluate scope (remove lowest-value features)
2. Parallel execution with additional development resources
3. Extend Phase 1 timeline but maintain feature quality
4. Defer non-critical connectors (Amazon, Substack) to Phase 2

**Impact**: Timeline but not core functionality

---

## Resource Requirements

### Development Resources
- **Primary Developer**: Full-time (26 weeks for all phases)
- **Design Support**: Part-time (UI/UX for plugin, visualization)
- **Testing**: Part-time (security testing for scrapers, UX testing)

### Infrastructure
- **Development Machine**: Modern laptop (16GB+ RAM for local LLMs)
- **Storage**: 100GB+ for vector DB and corpus
- **No Cloud Costs**: Fully local-first (optional Obsidian Sync ~$8/month)

### External Dependencies
- GetGather MCP (open-source)
- Ollama + LLaMA 3 (free, open-source)
- Qdrant (open-source)
- Obsidian (free for personal use)
- Python ecosystem (free)

### API Costs (Minimal)
- GitHub API: Free (5000 requests/hour)
- YouTube API: Free (10,000 units/day)
- Optional: OpenAI API for users wanting cloud LLM (~$10/month for moderate use)

**Total MVP Cost**: $0 infrastructure + $0 APIs = **$0 ongoing costs**

---

## Conclusion

This GOAP-based strategic action plan transforms the complex goal of building a personal knowledge management system into a series of well-defined, achievable actions with clear preconditions, effects, and validation criteria.

**Key Strengths**:
1. **Systematic Decomposition**: 26 clearly defined actions across 6 phases
2. **Risk Mitigation**: Identified 6 major risks with specific mitigation strategies
3. **Competitive Differentiation**: Unique cross-platform corpus approach
4. **Technical Pragmatism**: Local-first, privacy-focused, zero-cost architecture
5. **User-Centric**: Zero behavior change, smart surfacing, memory workflows
6. **Adaptive Planning**: 5 replanning triggers with backup strategies
7. **Measurable Success**: 10 concrete metrics with clear criteria

**MVP Timeline**: 14 weeks to working prototype with 5 sources, semantic search, and Obsidian integration

**Full Platform**: 36 weeks to complete system with knowledge graph, agentic discovery, and team features

**Next Steps**:
1. Validate GetGather setup (Week 1, Day 1)
2. Apply for YouTube API access (Week 1, Day 1)
3. Begin LinkedIn scraper design with stealth techniques (Week 1, Day 2)
4. Set up development environment and Obsidian vault (Week 1, Day 3)

The GOAP approach ensures that each action builds logically on previous achievements, with parallel execution opportunities identified to optimize timeline and cost.

# Technical Architecture: Kai Personal Knowledge Management System

## System Overview

Kai is a local-first, privacy-focused personal knowledge management system that aggregates data from multiple platforms into a unified, semantically searchable corpus integrated with Obsidian.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA SOURCES LAYER                          │
├─────────────────────────────────────────────────────────────────────┤
│  API-Based          │  Scraping-Required    │  Local                │
│  ─────────          │  ─────────────────    │  ─────                │
│  • GitHub Stars     │  • LinkedIn Saves     │  • PDF Files          │
│  • YouTube Lists    │  • Amazon Wishlists   │  • Archive Box        │
│  • Goodreads        │  • Substack Subs      │  • Local Markdown     │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      COLLECTION LAYER (Stage 1)                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   GetGather  │  │   Custom     │  │   Direct     │             │
│  │   MCP Server │  │   Scrapers   │  │   API        │             │
│  │   (Docker)   │  │   (Nodriver) │  │   Clients    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│         │                  │                  │                     │
│         └──────────────────┴──────────────────┘                     │
│                           │                                         │
│                           ▼                                         │
│                  ┌─────────────────┐                                │
│                  │  SQLite Storage │                                │
│                  │  (Raw JSON)     │                                │
│                  └─────────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   TRANSFORMATION LAYER (Stage 2)                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────────────────────────────────────────────┐            │
│  │         Markdown Generation Pipeline               │            │
│  │  ┌──────────────────────────────────────────────┐  │            │
│  │  │  1. JSON → Python Objects                    │  │            │
│  │  │  2. Metadata Extraction                      │  │            │
│  │  │  3. Tag Generation (LLM-assisted)            │  │            │
│  │  │  4. Template Rendering (Jinja2)              │  │            │
│  │  │  5. YAML Frontmatter Creation                │  │            │
│  │  └──────────────────────────────────────────────┘  │            │
│  └────────────────────────────────────────────────────┘            │
│                           │                                         │
│                           ▼                                         │
│              ┌─────────────────────────┐                            │
│              │  Obsidian Vault         │                            │
│              │  /sources/{platform}/   │                            │
│              │  *.md with frontmatter  │                            │
│              └─────────────────────────┘                            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   VECTORIZATION LAYER (Stage 3)                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────────┐          ┌────────────────┐                    │
│  │  Ollama        │          │  Qdrant        │                    │
│  │  (LLaMA 3)     │ ────────>│  Vector DB     │                    │
│  │  Embeddings    │          │  (Local)       │                    │
│  └────────────────┘          └────────────────┘                    │
│                                     │                               │
│                                     │                               │
│  ┌────────────────────────────────────────────┐                    │
│  │  Embedding Strategy:                       │                    │
│  │  • Chunk size: 512 tokens                  │                    │
│  │  • Overlap: 50 tokens                      │                    │
│  │  • Model: all-minilm-l6-v2 (384 dims)      │                    │
│  │  • Metadata indexed: tags, source, date    │                    │
│  └────────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      KNOWLEDGE GRAPH LAYER                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────┐          │
│  │  LangChain LLM Graph Transformer                     │          │
│  │  ┌────────────────────────────────────────────────┐  │          │
│  │  │  Entity Extraction:                            │  │          │
│  │  │  • People (authors, thought leaders)           │  │          │
│  │  │  • Topics (AI, RAG, embeddings)                │  │          │
│  │  │  • Resources (repos, videos, papers)           │  │          │
│  │  │  • Concepts (abstract ideas)                   │  │          │
│  │  │                                                │  │          │
│  │  │  Relationship Mapping:                         │  │          │
│  │  │  • MENTIONS, CITES, RELATES_TO                 │  │          │
│  │  │  • AUTHORED_BY, TAGGED_WITH                    │  │          │
│  │  │  • SAVED_ON_SAME_DAY (temporal)                │  │          │
│  │  └────────────────────────────────────────────────┘  │          │
│  └──────────────────────────────────────────────────────┘          │
│                           │                                         │
│                           ▼                                         │
│              ┌─────────────────────────┐                            │
│              │  Graph Database         │                            │
│              │  (NetworkX or Neo4j)    │                            │
│              │  Nodes: 500+            │                            │
│              │  Edges: 2000+           │                            │
│              └─────────────────────────┘                            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       QUERY & SEARCH LAYER                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────────────────────────────────────────────┐            │
│  │           Hybrid Search Engine                     │            │
│  │  ┌──────────────────────────────────────────────┐  │            │
│  │  │  User Query: "AI agent architectures"        │  │            │
│  │  │           │                                   │  │            │
│  │  │           ├──> Vector Search (semantic)       │  │            │
│  │  │           │    └─> Top 20 results            │  │            │
│  │  │           │                                   │  │            │
│  │  │           ├──> Keyword Search (BM25)          │  │            │
│  │  │           │    └─> Top 20 results            │  │            │
│  │  │           │                                   │  │            │
│  │  │           └──> Merge & Rank                   │  │            │
│  │  │                └─> Final 10 results           │  │            │
│  │  └──────────────────────────────────────────────┘  │            │
│  └────────────────────────────────────────────────────┘            │
│                                                                     │
│  ┌────────────────────────────────────────────────────┐            │
│  │           Contextual Surfacing Engine              │            │
│  │  • Current Obsidian note analysis                  │            │
│  │  • Recent search history                           │            │
│  │  • Active project tags                             │            │
│  │  • Temporal patterns (morning research vs evening) │            │
│  │  └─> Recommendations sidebar                       │            │
│  └────────────────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      USER INTERFACE LAYER                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Obsidian    │  │   CLI Tool   │  │  Web UI      │             │
│  │  Plugin      │  │   (Python)   │  │  (Phase 2)   │             │
│  │  (Primary)   │  │   (MVP)      │  │              │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│         │                  │                  │                     │
│         └──────────────────┴──────────────────┘                     │
│                           │                                         │
│                           ▼                                         │
│                  ┌─────────────────┐                                │
│                  │  User Experience │                                │
│                  │  • Search        │                                │
│                  │  • Browse        │                                │
│                  │  • Discover      │                                │
│                  │  • Visualize     │                                │
│                  └─────────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. Data Collection Layer

#### GetGather MCP Server
```yaml
Purpose: Unified data collection interface
Deployment: Docker container
API Endpoint: http://localhost:8000/mcp
Supported Sources: Goodreads (expandable)
Configuration: Environment variables
  - GOODREADS_EMAIL
  - GOODREADS_PASSWORD
  - Additional source credentials
```

#### Custom Scrapers
```python
# Stealth Configuration
from nodriver import Browser

class StealthScraper:
    def __init__(self):
        self.browser = Browser(
            headless=True,
            disable_webdriver_flag=True,
            random_user_agent=True
        )
        self.rate_limiter = RateLimiter(
            max_requests_per_hour=80,  # LinkedIn safe limit
            randomize_delay=True
        )

    async def scrape_linkedin_saves(self):
        # Human-like behavior simulation
        await self.random_mouse_movement()
        await self.random_scroll()
        await self.random_delay(3, 7)  # seconds
        # Extract saved posts
```

#### API Clients
```python
# GitHub Stars Client
class GitHubConnector:
    def __init__(self, token):
        self.client = Github(token)
        self.rate_limit = 5000  # requests/hour

    def get_starred_repos(self, user):
        starred = self.client.get_user(user).get_starred()
        return [
            {
                "title": repo.name,
                "description": repo.description,
                "url": repo.html_url,
                "stars": repo.stargazers_count,
                "language": repo.language,
                "topics": repo.get_topics(),
                "starred_at": repo.starred_at
            }
            for repo in starred
        ]
```

### 2. Storage Layer (SQLite)

#### Schema Design
```sql
-- Raw collected data
CREATE TABLE sources (
    id INTEGER PRIMARY KEY,
    platform TEXT NOT NULL,           -- github, linkedin, youtube, etc.
    item_id TEXT UNIQUE NOT NULL,     -- platform-specific ID
    raw_json TEXT NOT NULL,           -- original API/scrape response
    collected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status TEXT DEFAULT 'new'         -- new, processed, failed
);

-- Processed items ready for export
CREATE TABLE processed_items (
    id INTEGER PRIMARY KEY,
    source_id INTEGER REFERENCES sources(id),
    title TEXT NOT NULL,
    description TEXT,
    url TEXT,
    tags TEXT,                        -- JSON array
    category TEXT,
    markdown_path TEXT,               -- Obsidian vault path
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sync status tracking
CREATE TABLE sync_log (
    id INTEGER PRIMARY KEY,
    platform TEXT NOT NULL,
    sync_started TIMESTAMP,
    sync_completed TIMESTAMP,
    items_collected INTEGER,
    items_processed INTEGER,
    errors TEXT,                      -- JSON array of errors
    status TEXT                       -- success, partial, failed
);

-- Error tracking for retry logic
CREATE TABLE error_queue (
    id INTEGER PRIMARY KEY,
    source_id INTEGER REFERENCES sources(id),
    error_message TEXT,
    error_type TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    next_retry TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Transformation Layer

#### Markdown Generation Pipeline
```python
from jinja2 import Template
import yaml
from datetime import datetime

class MarkdownGenerator:
    def __init__(self):
        self.template = Template('''---
title: {{ title }}
source: {{ source }}
url: {{ url }}
tags: {{ tags | join(', ') }}
category: {{ category }}
saved_at: {{ saved_at }}
processed_at: {{ processed_at }}
---

# {{ title }}

{{ description }}

## Metadata
- **Source**: [{{ source }}]({{ url }})
- **Category**: {{ category }}
- **Tags**: {{ tags | join(', ') }}

## Content

{{ content }}

---
*Imported from {{ source }} on {{ processed_at }}*
''')

    def generate(self, item):
        # LLM-assisted tag generation
        tags = self.generate_tags(item['title'], item['description'])
        category = self.classify_category(item['title'], tags)

        markdown = self.template.render(
            title=item['title'],
            source=item['platform'],
            url=item['url'],
            tags=tags,
            category=category,
            saved_at=item['saved_at'],
            processed_at=datetime.now().isoformat(),
            description=item.get('description', ''),
            content=item.get('content', '')
        )

        return markdown

    def generate_tags(self, title, description):
        # Use local LLM for tag generation
        prompt = f"""Extract 3-5 relevant tags from this content:
        Title: {title}
        Description: {description}

        Return only tags, comma-separated."""

        response = self.llm.generate(prompt)
        return [tag.strip() for tag in response.split(',')]
```

#### Obsidian Folder Structure
```
obsidian-vault/
├── sources/
│   ├── github/
│   │   ├── anthropic-claude.md
│   │   ├── openai-gpt4.md
│   │   └── langchain.md
│   ├── linkedin/
│   │   ├── thought-leader-post-123.md
│   │   └── industry-insight-456.md
│   ├── youtube/
│   │   ├── ai-agents-tutorial.md
│   │   └── rag-architecture.md
│   ├── goodreads/
│   │   ├── building-second-brain.md
│   │   └── thinking-fast-slow.md
│   └── pdfs/
│       ├── attention-is-all-you-need.md
│       └── retrieval-augmented-generation.md
├── topics/
│   ├── ai-agents.md
│   ├── vector-databases.md
│   └── knowledge-management.md
├── daily-notes/
│   └── 2025-10-05.md
└── _meta/
    ├── sync-status.md
    └── statistics.md
```

### 4. Vectorization Layer

#### Qdrant Vector Database Setup
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
from sentence_transformers import SentenceTransformer

class VectorIndexer:
    def __init__(self):
        # Local Qdrant instance
        self.client = QdrantClient(path="/path/to/qdrant/storage")

        # Create collection
        self.client.create_collection(
            collection_name="kai_knowledge_base",
            vectors_config=VectorParams(
                size=384,  # all-minilm-l6-v2 dimension
                distance=Distance.COSINE
            )
        )

        # Local embedding model
        self.encoder = SentenceTransformer('all-minilm-l6-v2')

    def index_document(self, doc_id, text, metadata):
        # Chunk long documents
        chunks = self.chunk_text(text, max_tokens=512, overlap=50)

        points = []
        for idx, chunk in enumerate(chunks):
            # Generate embedding
            vector = self.encoder.encode(chunk).tolist()

            # Create point with metadata
            point = PointStruct(
                id=f"{doc_id}_{idx}",
                vector=vector,
                payload={
                    "text": chunk,
                    "doc_id": doc_id,
                    "chunk_index": idx,
                    "source": metadata['source'],
                    "tags": metadata['tags'],
                    "category": metadata['category'],
                    "url": metadata['url'],
                    "saved_at": metadata['saved_at']
                }
            )
            points.append(point)

        # Batch upsert
        self.client.upsert(
            collection_name="kai_knowledge_base",
            points=points
        )

    def chunk_text(self, text, max_tokens=512, overlap=50):
        # Simple word-based chunking
        words = text.split()
        chunks = []

        for i in range(0, len(words), max_tokens - overlap):
            chunk = ' '.join(words[i:i + max_tokens])
            chunks.append(chunk)

        return chunks
```

### 5. Knowledge Graph Layer

#### Entity and Relationship Extraction
```python
from langchain.graphs import LLMGraphTransformer
from langchain_community.llms import Ollama
import networkx as nx

class KnowledgeGraphBuilder:
    def __init__(self):
        self.llm = Ollama(model="llama3")
        self.graph_transformer = LLMGraphTransformer(llm=self.llm)
        self.graph = nx.MultiDiGraph()

    def extract_entities_and_relations(self, documents):
        for doc in documents:
            # Extract entities
            entities = self.extract_entities(doc)

            # Extract relationships
            relations = self.extract_relations(doc, entities)

            # Add to graph
            self.add_to_graph(entities, relations, doc)

    def extract_entities(self, doc):
        prompt = f"""Extract named entities from this text:
        {doc['content']}

        Return JSON with entities categorized as:
        - people (authors, thought leaders)
        - topics (concepts, technologies)
        - resources (tools, frameworks)
        - organizations

        Format: {{"people": [...], "topics": [...], ...}}"""

        response = self.llm.invoke(prompt)
        return json.loads(response)

    def extract_relations(self, doc, entities):
        # Use LLM to identify relationships
        prompt = f"""Identify relationships between these entities:
        Entities: {entities}
        Context: {doc['content'][:500]}

        Return relationships as: (entity1, relationship_type, entity2)
        Types: MENTIONS, AUTHORED_BY, RELATES_TO, CITES, IMPLEMENTS"""

        response = self.llm.invoke(prompt)
        return self.parse_relations(response)

    def add_to_graph(self, entities, relations, doc):
        # Add entity nodes
        for entity_type, entity_list in entities.items():
            for entity in entity_list:
                self.graph.add_node(
                    entity,
                    type=entity_type,
                    sources=[doc['url']]
                )

        # Add relationship edges
        for (source, rel_type, target) in relations:
            self.graph.add_edge(
                source,
                target,
                relationship=rel_type,
                doc_id=doc['id']
            )

    def export_for_visualization(self):
        # Export to formats compatible with Pyvis, Cytoscape
        return {
            "nodes": [
                {
                    "id": node,
                    "label": node,
                    "type": self.graph.nodes[node].get('type'),
                    "size": self.graph.degree(node)
                }
                for node in self.graph.nodes()
            ],
            "edges": [
                {
                    "source": edge[0],
                    "target": edge[1],
                    "relationship": edge[2].get('relationship')
                }
                for edge in self.graph.edges(data=True)
            ]
        }
```

### 6. Search & Query Layer

#### Hybrid Search Implementation
```python
class HybridSearchEngine:
    def __init__(self, vector_client, graph):
        self.vector_client = vector_client
        self.graph = graph
        self.encoder = SentenceTransformer('all-minilm-l6-v2')

    def search(self, query, filters=None, top_k=10):
        # 1. Vector search
        vector_results = self.vector_search(query, top_k=20)

        # 2. Keyword search (BM25)
        keyword_results = self.keyword_search(query, top_k=20)

        # 3. Graph-based recommendations
        graph_results = self.graph_search(query, top_k=10)

        # 4. Merge and rank
        merged = self.merge_results(
            vector_results,
            keyword_results,
            graph_results,
            weights=[0.5, 0.3, 0.2]  # Prioritize semantic
        )

        # 5. Apply filters
        if filters:
            merged = self.apply_filters(merged, filters)

        return merged[:top_k]

    def vector_search(self, query, top_k=20):
        query_vector = self.encoder.encode(query).tolist()

        results = self.vector_client.search(
            collection_name="kai_knowledge_base",
            query_vector=query_vector,
            limit=top_k
        )

        return [
            {
                "text": hit.payload['text'],
                "metadata": hit.payload,
                "score": hit.score,
                "type": "vector"
            }
            for hit in results
        ]

    def keyword_search(self, query, top_k=20):
        # Simple BM25 implementation
        # In production, use Elasticsearch or similar
        from rank_bms import BM25

        documents = self.get_all_documents()
        bm25 = BM25([doc['text'].split() for doc in documents])

        scores = bm25.get_scores(query.split())
        ranked = sorted(
            zip(documents, scores),
            key=lambda x: x[1],
            reverse=True
        )

        return [
            {
                "text": doc['text'],
                "metadata": doc,
                "score": score,
                "type": "keyword"
            }
            for doc, score in ranked[:top_k]
        ]

    def graph_search(self, query, top_k=10):
        # Find relevant entities in query
        entities = self.extract_query_entities(query)

        # Find connected nodes in graph
        related_nodes = set()
        for entity in entities:
            if entity in self.graph:
                # Get neighbors (depth=2)
                neighbors = nx.single_source_shortest_path_length(
                    self.graph, entity, cutoff=2
                )
                related_nodes.update(neighbors.keys())

        # Rank by PageRank or centrality
        pagerank = nx.pagerank(self.graph)
        ranked = sorted(
            [(node, pagerank[node]) for node in related_nodes],
            key=lambda x: x[1],
            reverse=True
        )

        return [
            {
                "entity": node,
                "score": score,
                "type": "graph",
                "connections": list(self.graph.neighbors(node))
            }
            for node, score in ranked[:top_k]
        ]

    def merge_results(self, *result_sets, weights):
        # Weighted fusion
        merged = {}

        for results, weight in zip(result_sets, weights):
            for result in results:
                key = result.get('text') or result.get('entity')
                if key not in merged:
                    merged[key] = {
                        "content": result,
                        "combined_score": 0,
                        "sources": []
                    }

                merged[key]['combined_score'] += result['score'] * weight
                merged[key]['sources'].append(result['type'])

        # Sort by combined score
        ranked = sorted(
            merged.values(),
            key=lambda x: x['combined_score'],
            reverse=True
        )

        return ranked
```

### 7. Contextual Surfacing Engine

```python
class ContextualSurfacing:
    def __init__(self, search_engine, obsidian_watcher):
        self.search_engine = search_engine
        self.obsidian_watcher = obsidian_watcher
        self.user_context = self.load_user_context()

    def get_recommendations(self):
        # Detect current context
        current_note = self.obsidian_watcher.get_active_note()
        recent_searches = self.user_context['recent_searches'][-5:]
        active_tags = self.extract_tags(current_note)

        # Generate contextual query
        context_query = self.generate_context_query(
            current_note,
            recent_searches,
            active_tags
        )

        # Search with context
        results = self.search_engine.search(
            context_query,
            filters={
                "tags": active_tags,
                "exclude_seen": True  # Don't show recently viewed
            },
            top_k=5
        )

        return results

    def generate_context_query(self, note, searches, tags):
        # Use LLM to synthesize context
        prompt = f"""Based on this context, suggest a search query:

        Current Note: {note['title']}
        Recent Searches: {', '.join(searches)}
        Active Tags: {', '.join(tags)}

        Generate a single search query that would find relevant saved content."""

        return self.llm.invoke(prompt)

    def update_user_context(self, action):
        # Track user actions for better recommendations
        self.user_context['actions'].append({
            "type": action['type'],
            "timestamp": datetime.now(),
            "note": action.get('note'),
            "query": action.get('query')
        })

        # Save context
        self.save_user_context()
```

## Data Flow Examples

### Example 1: GitHub Stars Sync
```
1. Cron job triggers sync (daily 3am)
2. GitHubConnector.get_starred_repos('username')
3. Store raw JSON in SQLite sources table
4. MarkdownGenerator.generate() creates .md files
5. Files written to obsidian-vault/sources/github/
6. VectorIndexer.index_document() embeds content
7. KnowledgeGraphBuilder.extract_entities() updates graph
8. User searches "AI frameworks" → finds newly added repos
```

### Example 2: LinkedIn Save Scraping
```
1. Cron job triggers (daily 2am)
2. StealthScraper.scrape_linkedin_saves()
   - Random delays between requests (3-7 seconds)
   - Human-like mouse movement simulation
   - Rate limit: 80 profiles/hour
3. Extract saved post data (title, author, content, link)
4. Store in SQLite with status='new'
5. Transformation pipeline:
   - Generate tags via LLM
   - Create markdown with frontmatter
   - Save to obsidian-vault/sources/linkedin/
6. Vectorization: Chunks embedded, stored in Qdrant
7. Knowledge graph: Extract people, topics, relationships
8. Available in search within 24 hours
```

### Example 3: Semantic Search Query
```
User Query: "articles about RAG architecture I saved last month"

1. Query Parser extracts:
   - Topic: "RAG architecture"
   - Time filter: last month
   - Source: all

2. Vector Search:
   - Encode query → embedding vector
   - Search Qdrant with time filter
   - Get top 20 semantic matches

3. Keyword Search:
   - BM25 on "RAG", "architecture"
   - Filter by date
   - Get top 20 keyword matches

4. Graph Search:
   - Find "RAG" node in knowledge graph
   - Get connected nodes (depth=2)
   - Rank by centrality

5. Merge Results:
   - Combine with weights [0.5, 0.3, 0.2]
   - Deduplicate
   - Return top 10

6. Display:
   - Show results with snippets
   - Highlight matching terms
   - Link to source in Obsidian
   - Show related entities from graph
```

## Deployment Architecture

### Local-First Setup (MVP)
```
User's Machine:
├── Docker Container: GetGather MCP
│   └── Port 8000: API endpoint
├── Ollama Service
│   └── LLaMA 3 model loaded
├── Qdrant Service
│   └── Local storage: ~/kai/qdrant/
├── Obsidian Application
│   └── Vault: ~/kai/obsidian-vault/
├── Python Application: Kai
│   ├── Connectors (data collection)
│   ├── Pipelines (transformation)
│   ├── Indexers (vectorization)
│   └── CLI (search interface)
└── SQLite Database: ~/kai/kai.db
```

### System Requirements
- **CPU**: 4+ cores (for local LLM inference)
- **RAM**: 16GB+ (8GB for LLaMA 3, 4GB for Qdrant, 4GB for apps)
- **Storage**: 100GB+ (vector DB grows with corpus)
- **OS**: macOS, Linux, Windows (Docker required)

### Cron Jobs (Automated Sync)
```cron
# Daily syncs at 2-4am (low-activity hours)
0 2 * * * /usr/local/bin/kai sync linkedin
0 3 * * * /usr/local/bin/kai sync github
0 4 * * * /usr/local/bin/kai sync youtube

# Weekly full reindex (Sundays 1am)
0 1 * * 0 /usr/local/bin/kai reindex --full

# Hourly context updates (for recommendations)
0 * * * * /usr/local/bin/kai update-context
```

## Performance Optimization

### Caching Strategy
```python
# Redis cache for frequent queries
class SearchCache:
    def __init__(self):
        self.cache = {}
        self.ttl = 3600  # 1 hour

    def get(self, query):
        if query in self.cache:
            result, timestamp = self.cache[query]
            if time.time() - timestamp < self.ttl:
                return result
        return None

    def set(self, query, result):
        self.cache[query] = (result, time.time())
```

### Incremental Indexing
```python
# Only index new/updated documents
def incremental_sync():
    # Get last sync timestamp
    last_sync = get_last_sync_time()

    # Fetch only new items since last sync
    new_items = fetch_items_since(last_sync)

    # Process only new items
    for item in new_items:
        process_item(item)

    # Update sync timestamp
    update_sync_time()
```

### Lazy Loading for Visualization
```python
# Load graph nodes on-demand
def get_graph_view(center_node, depth=1):
    # Only load nodes within depth from center
    subgraph = nx.ego_graph(self.graph, center_node, radius=depth)
    return subgraph
```

## Security & Privacy

### Credential Management
```python
# Use keyring for secure credential storage
import keyring

class CredentialManager:
    def store(self, service, username, password):
        keyring.set_password(service, username, password)

    def retrieve(self, service, username):
        return keyring.get_password(service, username)

# Environment variables for Docker
# .env file (gitignored)
GITHUB_TOKEN=ghp_xxxxx
YOUTUBE_API_KEY=AIzaSyxxxxx
```

### Data Privacy
- All data stored locally (no cloud uploads)
- Optional encrypted backups
- User controls all credentials
- Open-source codebase (auditable)

## Monitoring & Observability

### Logging Strategy
```python
import logging

logging.basicConfig(
    filename='/var/log/kai/sync.log',
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger('kai.sync')

# Log sync operations
logger.info(f"Sync started: platform={platform}, items={count}")
logger.error(f"Sync failed: platform={platform}, error={error}")
```

### Metrics Dashboard
```python
# Track key metrics
metrics = {
    "total_items": count_all_items(),
    "sources_connected": count_active_sources(),
    "last_sync_times": get_last_sync_times(),
    "vector_db_size": get_qdrant_size(),
    "search_queries_today": count_todays_searches(),
    "avg_query_time": calculate_avg_query_time()
}

# Export to Obsidian dashboard note
generate_metrics_note(metrics)
```

## Future Architecture Considerations

### Phase 2 Enhancements
- **Mobile Access**: Read-only API for mobile apps
- **Web Interface**: React-based search UI
- **Real-time Sync**: WebSocket-based live updates
- **Collaborative Features**: Shared collections via Git

### Scalability Path
- **Vector DB Scaling**: Migrate to Milvus for > 100k documents
- **Graph DB**: Neo4j for complex relationship queries
- **Distributed Indexing**: Celery for parallel processing
- **Cloud Option**: Optional cloud deployment for teams

---

This architecture prioritizes local-first privacy, zero operational costs, and modular extensibility while maintaining high performance for personal-scale knowledge management.

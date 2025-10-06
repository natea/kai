# MVP Implementation Guide: Kai Personal Knowledge Management System

## MVP Overview

**Timeline**: 14 weeks (3.5 months)
**Scope**: 5 data sources, semantic search, Obsidian sync
**Goal**: Prove core value proposition with minimal viable feature set

---

## Phase 1: Week 1-2 - Foundation Setup

### Week 1: Development Environment

#### Day 1-2: Project Initialization
```bash
# Create project structure
mkdir -p kai/{connectors/{getgather,custom,api},pipeline,search,storage,tests}
cd kai

# Initialize Python project
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install \
    requests \
    beautifulsoup4 \
    playwright \
    nodriver \
    jinja2 \
    pyyaml \
    sentence-transformers \
    qdrant-client \
    langchain \
    langchain-community \
    ollama \
    sqlite-utils \
    python-dotenv \
    click

# Create requirements.txt
pip freeze > requirements.txt

# Setup Docker for GetGather
docker pull getgather/mcp-server:latest
docker run -d -p 8000:8000 --name getgather getgather/mcp-server
```

#### Day 3-4: Obsidian Vault Setup
```bash
# Create Obsidian vault structure
mkdir -p ~/kai-vault/sources/{github,linkedin,youtube,goodreads,pdfs}
mkdir -p ~/kai-vault/topics
mkdir -p ~/kai-vault/daily-notes
mkdir -p ~/kai-vault/_meta

# Create templates
cat > ~/kai-vault/_templates/source-item.md << 'EOF'
---
title: {{ title }}
source: {{ source }}
url: {{ url }}
tags: {{ tags | join(', ') }}
category: {{ category }}
saved_at: {{ saved_at }}
---

# {{ title }}

{{ description }}

## Metadata
- **Source**: [{{ source }}]({{ url }})
- **Category**: {{ category }}
- **Tags**: {{ tags | join(', ') }}

{{ content }}

---
*Imported from {{ source }} on {{ processed_at }}*
EOF

# Open vault in Obsidian
open -a Obsidian ~/kai-vault
```

#### Day 5-7: Database Schema
```python
# storage/db.py
import sqlite3
from datetime import datetime
import json

class KaiDatabase:
    def __init__(self, db_path="kai.db"):
        self.conn = sqlite3.connect(db_path)
        self.create_tables()

    def create_tables(self):
        cursor = self.conn.cursor()

        # Sources table
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS sources (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                platform TEXT NOT NULL,
                item_id TEXT UNIQUE NOT NULL,
                raw_json TEXT NOT NULL,
                collected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                status TEXT DEFAULT 'new'
            )
        ''')

        # Processed items
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS processed_items (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                source_id INTEGER REFERENCES sources(id),
                title TEXT NOT NULL,
                description TEXT,
                url TEXT,
                tags TEXT,
                category TEXT,
                markdown_path TEXT,
                processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')

        # Sync log
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS sync_log (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                platform TEXT NOT NULL,
                sync_started TIMESTAMP,
                sync_completed TIMESTAMP,
                items_collected INTEGER,
                items_processed INTEGER,
                errors TEXT,
                status TEXT
            )
        ''')

        # Error queue
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS error_queue (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                source_id INTEGER REFERENCES sources(id),
                error_message TEXT,
                error_type TEXT,
                retry_count INTEGER DEFAULT 0,
                max_retries INTEGER DEFAULT 3,
                next_retry TIMESTAMP,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')

        self.conn.commit()

    def insert_source(self, platform, item_id, raw_json):
        cursor = self.conn.cursor()
        cursor.execute('''
            INSERT OR REPLACE INTO sources (platform, item_id, raw_json)
            VALUES (?, ?, ?)
        ''', (platform, item_id, json.dumps(raw_json)))
        self.conn.commit()
        return cursor.lastrowid

    def get_new_sources(self, platform=None):
        cursor = self.conn.cursor()
        if platform:
            cursor.execute('''
                SELECT * FROM sources
                WHERE status = 'new' AND platform = ?
            ''', (platform,))
        else:
            cursor.execute("SELECT * FROM sources WHERE status = 'new'")
        return cursor.fetchall()

    def mark_processed(self, source_id):
        cursor = self.conn.cursor()
        cursor.execute('''
            UPDATE sources SET status = 'processed'
            WHERE id = ?
        ''', (source_id,))
        self.conn.commit()
```

**Deliverables Week 1-2**:
- [x] Python environment configured
- [x] Docker GetGather running
- [x] Obsidian vault structure created
- [x] SQLite database initialized
- [x] Basic project structure in place

---

## Phase 2: Week 3-6 - Data Connectors

### Week 3: GitHub Stars Connector

#### Implementation
```python
# connectors/api/github.py
from github import Github
import os
from datetime import datetime

class GitHubConnector:
    def __init__(self, token=None):
        self.token = token or os.getenv('GITHUB_TOKEN')
        self.client = Github(self.token)

    def get_starred_repos(self, username):
        """Fetch all starred repositories for a user"""
        user = self.client.get_user(username)
        starred = user.get_starred()

        results = []
        for repo in starred:
            try:
                results.append({
                    "item_id": f"github_star_{repo.id}",
                    "title": repo.full_name,
                    "description": repo.description or "",
                    "url": repo.html_url,
                    "stars": repo.stargazers_count,
                    "language": repo.language or "Unknown",
                    "topics": repo.get_topics(),
                    "starred_at": repo.created_at.isoformat(),
                    "last_updated": repo.updated_at.isoformat(),
                    "platform": "github"
                })
            except Exception as e:
                print(f"Error processing {repo.full_name}: {e}")
                continue

        return results

    def sync(self, db, username):
        """Sync starred repos to database"""
        print(f"Syncing GitHub stars for {username}...")

        repos = self.get_starred_repos(username)

        for repo in repos:
            db.insert_source(
                platform="github",
                item_id=repo['item_id'],
                raw_json=repo
            )

        print(f"Synced {len(repos)} GitHub stars")
        return len(repos)

# Test script
if __name__ == "__main__":
    from storage.db import KaiDatabase

    db = KaiDatabase()
    connector = GitHubConnector()
    connector.sync(db, "your-username")
```

### Week 4: Goodreads via GetGather

#### Implementation
```python
# connectors/getgather/goodreads.py
import requests
import os

class GoodreadsConnector:
    def __init__(self):
        self.base_url = "http://localhost:8000/mcp"
        self.email = os.getenv('GOODREADS_EMAIL')
        self.password = os.getenv('GOODREADS_PASSWORD')

    def get_reading_list(self):
        """Fetch user's Goodreads library via GetGather"""
        response = requests.post(
            f"{self.base_url}/goodreads/library",
            json={
                "email": self.email,
                "password": self.password
            }
        )

        if response.status_code == 200:
            books = response.json()
            return [
                {
                    "item_id": f"goodreads_book_{book['id']}",
                    "title": book['title'],
                    "description": book.get('description', ''),
                    "url": book['url'],
                    "author": book['author'],
                    "rating": book.get('rating'),
                    "shelves": book.get('shelves', []),
                    "added_at": book['date_added'],
                    "platform": "goodreads"
                }
                for book in books
            ]
        else:
            raise Exception(f"GetGather API error: {response.status_code}")

    def sync(self, db):
        """Sync Goodreads library to database"""
        print("Syncing Goodreads library...")

        books = self.get_reading_list()

        for book in books:
            db.insert_source(
                platform="goodreads",
                item_id=book['item_id'],
                raw_json=book
            )

        print(f"Synced {len(books)} Goodreads books")
        return len(books)
```

### Week 5: YouTube Playlists

#### Implementation
```python
# connectors/api/youtube.py
from googleapiclient.discovery import build
import os

class YouTubeConnector:
    def __init__(self, api_key=None):
        self.api_key = api_key or os.getenv('YOUTUBE_API_KEY')
        self.youtube = build('youtube', 'v3', developerKey=self.api_key)

    def get_playlists(self, channel_id=None):
        """Fetch user's playlists or specific channel's playlists"""
        request = self.youtube.playlists().list(
            part="snippet,contentDetails",
            channelId=channel_id,
            maxResults=50
        )
        response = request.execute()

        playlists = []
        for item in response.get('items', []):
            playlists.append({
                "item_id": f"youtube_playlist_{item['id']}",
                "title": item['snippet']['title'],
                "description": item['snippet']['description'],
                "url": f"https://www.youtube.com/playlist?list={item['id']}",
                "video_count": item['contentDetails']['itemCount'],
                "created_at": item['snippet']['publishedAt'],
                "platform": "youtube"
            })

        return playlists

    def get_playlist_videos(self, playlist_id):
        """Fetch all videos in a playlist"""
        videos = []
        next_page_token = None

        while True:
            request = self.youtube.playlistItems().list(
                part="snippet",
                playlistId=playlist_id,
                maxResults=50,
                pageToken=next_page_token
            )
            response = request.execute()

            for item in response['items']:
                videos.append({
                    "item_id": f"youtube_video_{item['snippet']['resourceId']['videoId']}",
                    "title": item['snippet']['title'],
                    "description": item['snippet']['description'],
                    "url": f"https://www.youtube.com/watch?v={item['snippet']['resourceId']['videoId']}",
                    "channel": item['snippet']['channelTitle'],
                    "added_at": item['snippet']['publishedAt'],
                    "platform": "youtube"
                })

            next_page_token = response.get('nextPageToken')
            if not next_page_token:
                break

        return videos

    def sync(self, db, channel_id):
        """Sync playlists and videos to database"""
        print(f"Syncing YouTube playlists...")

        playlists = self.get_playlists(channel_id)
        total_videos = 0

        for playlist in playlists:
            # Save playlist
            db.insert_source(
                platform="youtube",
                item_id=playlist['item_id'],
                raw_json=playlist
            )

            # Save videos in playlist
            videos = self.get_playlist_videos(playlist['item_id'].replace('youtube_playlist_', ''))
            for video in videos:
                db.insert_source(
                    platform="youtube",
                    item_id=video['item_id'],
                    raw_json=video
                )
                total_videos += 1

        print(f"Synced {len(playlists)} playlists, {total_videos} videos")
        return total_videos
```

### Week 6: LinkedIn Scraper (High Risk)

#### Implementation with Stealth Techniques
```python
# connectors/custom/linkedin_scraper.py
import asyncio
import random
from nodriver import start, Browser, cdp
import time

class LinkedInScraper:
    def __init__(self):
        self.rate_limit = 80  # profiles per hour
        self.request_count = 0
        self.start_time = time.time()

    async def create_browser(self):
        """Create stealth browser instance"""
        browser = await start(
            headless=False,  # Start visible for debugging
            disable_gpu=True,
            user_data_dir="/tmp/kai-linkedin-profile"
        )
        return browser

    async def random_delay(self, min_seconds=3, max_seconds=7):
        """Simulate human-like delays"""
        delay = random.uniform(min_seconds, max_seconds)
        await asyncio.sleep(delay)

    async def human_like_scroll(self, page):
        """Simulate human scrolling behavior"""
        for _ in range(random.randint(2, 5)):
            scroll_amount = random.randint(200, 600)
            await page.evaluate(f"window.scrollBy(0, {scroll_amount})")
            await asyncio.sleep(random.uniform(0.5, 1.5))

    async def login(self, browser, email, password):
        """Login to LinkedIn"""
        page = await browser.get("https://www.linkedin.com/login")
        await self.random_delay(2, 4)

        # Type email (human-like)
        email_input = await page.find("input#username")
        for char in email:
            await email_input.send_keys(char)
            await asyncio.sleep(random.uniform(0.05, 0.15))

        await self.random_delay(1, 2)

        # Type password
        password_input = await page.find("input#password")
        for char in password:
            await password_input.send_keys(char)
            await asyncio.sleep(random.uniform(0.05, 0.15))

        # Click login
        login_button = await page.find("button[type='submit']")
        await login_button.click()

        await self.random_delay(3, 5)

    async def get_saved_posts(self, browser):
        """Scrape saved posts from LinkedIn"""
        page = await browser.get("https://www.linkedin.com/my-items/saved-posts/")
        await self.random_delay(3, 5)

        saved_posts = []

        # Scroll to load more posts
        await self.human_like_scroll(page)
        await self.random_delay(2, 4)

        # Extract posts (simplified - real implementation needs more robust selectors)
        posts_elements = await page.select_all(".artdeco-card")

        for post in posts_elements:
            try:
                # Rate limiting check
                if self.request_count >= self.rate_limit:
                    elapsed = time.time() - self.start_time
                    if elapsed < 3600:  # 1 hour
                        wait_time = 3600 - elapsed
                        print(f"Rate limit reached. Waiting {wait_time:.0f} seconds...")
                        await asyncio.sleep(wait_time)
                        self.request_count = 0
                        self.start_time = time.time()

                # Extract data
                title = await post.find("span.break-words").text
                author = await post.find("span.update-components-actor__name").text
                link = await post.find("a.app-aware-link").get_attribute("href")

                saved_posts.append({
                    "item_id": f"linkedin_post_{hash(link)}",
                    "title": title,
                    "author": author,
                    "url": link,
                    "saved_at": time.time(),
                    "platform": "linkedin"
                })

                self.request_count += 1
                await self.random_delay(1, 3)

            except Exception as e:
                print(f"Error extracting post: {e}")
                continue

        return saved_posts

    async def sync(self, db, email, password):
        """Sync LinkedIn saved posts to database"""
        print("Starting LinkedIn scraper...")
        print("⚠️  Using stealth mode with rate limiting")

        browser = await self.create_browser()

        try:
            await self.login(browser, email, password)
            posts = await self.get_saved_posts(browser)

            for post in posts:
                db.insert_source(
                    platform="linkedin",
                    item_id=post['item_id'],
                    raw_json=post
                )

            print(f"Synced {len(posts)} LinkedIn saved posts")
            return len(posts)

        except Exception as e:
            print(f"LinkedIn scraper error: {e}")
            raise

        finally:
            await browser.close()

# Usage
if __name__ == "__main__":
    from storage.db import KaiDatabase
    import os

    db = KaiDatabase()
    scraper = LinkedInScraper()

    email = os.getenv('LINKEDIN_EMAIL')
    password = os.getenv('LINKEDIN_PASSWORD')

    asyncio.run(scraper.sync(db, email, password))
```

**⚠️ LinkedIn Scraper Warnings**:
- Test with burner account first
- Monitor for detection (CAPTCHAs, login challenges)
- Have fallback: manual CSV export if scraping fails
- Consider manual refresh token approach instead

**Deliverables Week 3-6**:
- [x] GitHub connector functional (API-based)
- [x] Goodreads connector via GetGather
- [x] YouTube connector functional (API-based)
- [x] LinkedIn scraper implemented (high-risk, needs testing)
- [x] All data flowing into SQLite

---

## Phase 3: Week 7-8 - PDF Indexing

### PDF Processing Pipeline
```python
# connectors/custom/pdf_indexer.py
import os
from PyPDF2 import PdfReader
import pdfplumber
from pathlib import Path
import hashlib

class PDFIndexer:
    def __init__(self, pdf_directory):
        self.pdf_directory = Path(pdf_directory)

    def extract_text_pypdf(self, pdf_path):
        """Extract text using PyPDF2"""
        try:
            reader = PdfReader(pdf_path)
            text = ""
            for page in reader.pages:
                text += page.extract_text()
            return text
        except Exception as e:
            print(f"PyPDF2 failed for {pdf_path}: {e}")
            return None

    def extract_text_pdfplumber(self, pdf_path):
        """Extract text using pdfplumber (better for complex PDFs)"""
        try:
            with pdfplumber.open(pdf_path) as pdf:
                text = ""
                for page in pdf.pages:
                    text += page.extract_text()
                return text
        except Exception as e:
            print(f"pdfplumber failed for {pdf_path}: {e}")
            return None

    def extract_metadata(self, pdf_path):
        """Extract PDF metadata"""
        try:
            reader = PdfReader(pdf_path)
            metadata = reader.metadata
            return {
                "title": metadata.get('/Title', Path(pdf_path).stem),
                "author": metadata.get('/Author', 'Unknown'),
                "subject": metadata.get('/Subject', ''),
                "creator": metadata.get('/Creator', ''),
                "creation_date": metadata.get('/CreationDate', '')
            }
        except:
            return {
                "title": Path(pdf_path).stem,
                "author": "Unknown"
            }

    def index_pdf(self, pdf_path):
        """Index a single PDF"""
        # Try pdfplumber first (better extraction)
        text = self.extract_text_pdfplumber(pdf_path)

        # Fallback to PyPDF2
        if not text or len(text) < 100:
            text = self.extract_text_pypdf(pdf_path)

        if not text:
            raise Exception(f"Could not extract text from {pdf_path}")

        metadata = self.extract_metadata(pdf_path)

        # Generate unique ID based on file content
        file_hash = hashlib.md5(open(pdf_path, 'rb').read()).hexdigest()

        return {
            "item_id": f"pdf_{file_hash}",
            "title": metadata['title'],
            "author": metadata['author'],
            "description": metadata.get('subject', ''),
            "content": text,
            "file_path": str(pdf_path),
            "url": f"file://{pdf_path}",
            "platform": "pdf"
        }

    def sync(self, db):
        """Index all PDFs in directory"""
        print(f"Indexing PDFs in {self.pdf_directory}...")

        pdf_files = list(self.pdf_directory.glob("**/*.pdf"))
        print(f"Found {len(pdf_files)} PDF files")

        indexed = 0
        failed = 0

        for pdf_path in pdf_files:
            try:
                pdf_data = self.index_pdf(pdf_path)
                db.insert_source(
                    platform="pdf",
                    item_id=pdf_data['item_id'],
                    raw_json=pdf_data
                )
                indexed += 1
                print(f"✓ {pdf_path.name}")

            except Exception as e:
                print(f"✗ {pdf_path.name}: {e}")
                failed += 1

        print(f"\nIndexed: {indexed} | Failed: {failed}")
        return indexed

# Usage
if __name__ == "__main__":
    from storage.db import KaiDatabase

    db = KaiDatabase()
    indexer = PDFIndexer("/Users/you/Documents/Papers")
    indexer.sync(db)
```

**Deliverables Week 7-8**:
- [x] PDF text extraction working
- [x] Metadata extraction functional
- [x] Batch indexing of PDF directory
- [x] Error handling for corrupted PDFs

---

## Phase 4: Week 9-10 - Markdown Export Pipeline

### Markdown Generation
```python
# pipeline/markdown_generator.py
from jinja2 import Template
import yaml
from pathlib import Path
from datetime import datetime
import json

class MarkdownGenerator:
    def __init__(self, vault_path):
        self.vault_path = Path(vault_path)
        self.template = self.load_template()

    def load_template(self):
        return Template('''---
title: {{ title }}
source: {{ source }}
url: {{ url }}
tags: [{{ tags | join(', ') }}]
category: {{ category }}
saved_at: {{ saved_at }}
---

# {{ title }}

{{ description }}

## Metadata
- **Source**: {{ source }}
- **URL**: [Link]({{ url }})
- **Category**: {{ category }}
- **Saved**: {{ saved_at }}

{% if content %}
## Content

{{ content }}
{% endif %}

---
*Imported from {{ source }} on {{ processed_at }}*
''')

    def generate_tags(self, title, description):
        """Generate tags using simple keyword extraction (TODO: LLM)"""
        # For MVP, simple keyword extraction
        # Phase 2: Replace with Ollama LLM
        keywords = set()

        text = f"{title} {description}".lower()

        # Common tech keywords
        tech_keywords = [
            'ai', 'machine learning', 'llm', 'rag', 'embeddings',
            'vector database', 'agent', 'python', 'javascript',
            'react', 'node', 'api', 'database', 'cloud'
        ]

        for keyword in tech_keywords:
            if keyword in text:
                keywords.add(keyword.replace(' ', '-'))

        return list(keywords) if keywords else ['uncategorized']

    def classify_category(self, tags):
        """Classify into categories based on tags"""
        category_map = {
            'ai': ['ai', 'machine-learning', 'llm', 'rag'],
            'development': ['python', 'javascript', 'react', 'api'],
            'infrastructure': ['database', 'cloud', 'docker'],
            'reading': ['book', 'article', 'paper']
        }

        for category, category_tags in category_map.items():
            if any(tag in category_tags for tag in tags):
                return category

        return 'general'

    def generate(self, item):
        """Generate markdown for an item"""
        # Generate tags and category
        tags = self.generate_tags(item.get('title', ''), item.get('description', ''))
        category = self.classify_category(tags)

        # Render template
        markdown = self.template.render(
            title=item.get('title', 'Untitled'),
            source=item.get('platform', 'unknown'),
            url=item.get('url', ''),
            tags=tags,
            category=category,
            saved_at=item.get('saved_at', datetime.now().isoformat()),
            description=item.get('description', ''),
            content=item.get('content', ''),
            processed_at=datetime.now().strftime('%Y-%m-%d %H:%M')
        )

        return markdown, tags, category

    def save(self, item, markdown):
        """Save markdown to Obsidian vault"""
        platform = item.get('platform', 'unknown')
        item_id = item.get('item_id', 'unknown')

        # Sanitize filename
        safe_title = "".join(c for c in item.get('title', item_id) if c.isalnum() or c in (' ', '-', '_')).rstrip()
        safe_title = safe_title[:100]  # Limit length

        # Determine path
        platform_dir = self.vault_path / 'sources' / platform
        platform_dir.mkdir(parents=True, exist_ok=True)

        file_path = platform_dir / f"{safe_title}.md"

        # Write file
        with open(file_path, 'w', encoding='utf-8') as f:
            f.write(markdown)

        return str(file_path)

    def process_batch(self, db):
        """Process all new items from database"""
        new_sources = db.get_new_sources()
        print(f"Processing {len(new_sources)} new items...")

        processed = 0
        for source in new_sources:
            try:
                source_id, platform, item_id, raw_json, *_ = source
                item = json.loads(raw_json)

                # Generate markdown
                markdown, tags, category = self.generate(item)

                # Save to vault
                markdown_path = self.save(item, markdown)

                # Record in database
                db.conn.execute('''
                    INSERT INTO processed_items
                    (source_id, title, description, url, tags, category, markdown_path)
                    VALUES (?, ?, ?, ?, ?, ?, ?)
                ''', (
                    source_id,
                    item.get('title'),
                    item.get('description'),
                    item.get('url'),
                    json.dumps(tags),
                    category,
                    markdown_path
                ))

                # Mark as processed
                db.mark_processed(source_id)

                processed += 1
                print(f"✓ {item.get('title', item_id)}")

            except Exception as e:
                print(f"✗ Error processing {item_id}: {e}")
                continue

        db.conn.commit()
        print(f"\nProcessed {processed} items")
        return processed

# Usage
if __name__ == "__main__":
    from storage.db import KaiDatabase

    db = KaiDatabase()
    generator = MarkdownGenerator("~/kai-vault")
    generator.process_batch(db)
```

**Deliverables Week 9-10**:
- [x] Markdown template system working
- [x] Tag generation (basic keyword extraction)
- [x] Category classification
- [x] Batch processing of all sources
- [x] Files appearing in Obsidian vault

---

## Phase 5: Week 11-12 - Semantic Search

### Ollama Setup
```bash
# Install Ollama
brew install ollama  # macOS
# or download from ollama.ai

# Pull embedding model
ollama pull all-minilm

# Pull LLM for future use
ollama pull llama3
```

### Vector Database Implementation
```python
# search/vector_search.py
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
from sentence_transformers import SentenceTransformer
import json

class VectorSearch:
    def __init__(self, storage_path="./qdrant_storage"):
        # Initialize local Qdrant
        self.client = QdrantClient(path=storage_path)

        # Create collection if not exists
        try:
            self.client.get_collection("kai_knowledge_base")
        except:
            self.client.create_collection(
                collection_name="kai_knowledge_base",
                vectors_config=VectorParams(
                    size=384,  # all-minilm-l6-v2
                    distance=Distance.COSINE
                )
            )

        # Load embedding model
        self.encoder = SentenceTransformer('all-MiniLM-L6-v2')

    def chunk_text(self, text, max_length=500, overlap=50):
        """Split text into overlapping chunks"""
        words = text.split()
        chunks = []

        for i in range(0, len(words), max_length - overlap):
            chunk = ' '.join(words[i:i + max_length])
            if len(chunk) > 100:  # Skip very small chunks
                chunks.append(chunk)

        return chunks if chunks else [text]

    def index_document(self, doc_id, text, metadata):
        """Index a document with chunks"""
        chunks = self.chunk_text(text)

        points = []
        for idx, chunk in enumerate(chunks):
            # Generate embedding
            vector = self.encoder.encode(chunk).tolist()

            # Create point
            point = PointStruct(
                id=f"{doc_id}_{idx}",
                vector=vector,
                payload={
                    "text": chunk,
                    "doc_id": doc_id,
                    "chunk_index": idx,
                    "title": metadata.get('title', ''),
                    "source": metadata.get('source', ''),
                    "url": metadata.get('url', ''),
                    "tags": metadata.get('tags', []),
                    "category": metadata.get('category', ''),
                    "saved_at": metadata.get('saved_at', '')
                }
            )
            points.append(point)

        # Batch upsert
        self.client.upsert(
            collection_name="kai_knowledge_base",
            points=points
        )

    def search(self, query, filters=None, top_k=10):
        """Semantic search"""
        # Encode query
        query_vector = self.encoder.encode(query).tolist()

        # Search
        results = self.client.search(
            collection_name="kai_knowledge_base",
            query_vector=query_vector,
            limit=top_k,
            query_filter=filters
        )

        # Format results
        formatted = []
        for hit in results:
            formatted.append({
                "title": hit.payload['title'],
                "text": hit.payload['text'],
                "source": hit.payload['source'],
                "url": hit.payload['url'],
                "score": hit.score,
                "tags": hit.payload.get('tags', []),
                "category": hit.payload.get('category', '')
            })

        return formatted

    def index_all_from_db(self, db):
        """Index all processed items from database"""
        cursor = db.conn.cursor()
        cursor.execute("SELECT * FROM processed_items")
        items = cursor.fetchall()

        print(f"Indexing {len(items)} documents...")

        for item in items:
            item_id, source_id, title, description, url, tags, category, markdown_path, _ = item

            # Read markdown file
            try:
                with open(markdown_path, 'r') as f:
                    content = f.read()
            except:
                content = f"{title} {description}"

            # Index
            metadata = {
                "title": title,
                "source": source_id,
                "url": url,
                "tags": json.loads(tags) if tags else [],
                "category": category
            }

            self.index_document(f"doc_{item_id}", content, metadata)
            print(f"✓ {title}")

        print(f"Indexed {len(items)} documents")

# Usage
if __name__ == "__main__":
    from storage.db import KaiDatabase

    db = KaiDatabase()
    search = VectorSearch()
    search.index_all_from_db(db)

    # Test search
    results = search.search("AI agents and LLMs", top_k=5)
    for i, result in enumerate(results):
        print(f"\n{i+1}. {result['title']} (score: {result['score']:.2f})")
        print(f"   {result['text'][:200]}...")
```

### CLI Search Interface
```python
# cli/search_cli.py
import click
from search.vector_search import VectorSearch
from storage.db import KaiDatabase
import json

@click.group()
def cli():
    """Kai Knowledge Base CLI"""
    pass

@cli.command()
@click.argument('query')
@click.option('--source', help='Filter by source (github, linkedin, etc.)')
@click.option('--category', help='Filter by category')
@click.option('--top-k', default=10, help='Number of results')
def search(query, source, category, top_k):
    """Search your knowledge base"""
    search_engine = VectorSearch()

    # Build filters
    filters = {}
    if source:
        filters['source'] = source
    if category:
        filters['category'] = category

    # Search
    results = search_engine.search(query, filters=filters if filters else None, top_k=top_k)

    # Display results
    click.echo(f"\n🔍 Found {len(results)} results for: '{query}'\n")

    for i, result in enumerate(results):
        click.echo(f"{i+1}. {result['title']}")
        click.echo(f"   Source: {result['source']} | Score: {result['score']:.2f}")
        click.echo(f"   {result['text'][:200]}...")
        click.echo(f"   {result['url']}\n")

@cli.command()
@click.argument('platform')
def sync(platform):
    """Sync data from a platform"""
    db = KaiDatabase()

    if platform == 'github':
        from connectors.api.github import GitHubConnector
        connector = GitHubConnector()
        connector.sync(db, "your-username")

    elif platform == 'linkedin':
        from connectors.custom.linkedin_scraper import LinkedInScraper
        import asyncio
        scraper = LinkedInScraper()
        asyncio.run(scraper.sync(db, email, password))

    # ... other platforms

    click.echo(f"✓ Synced {platform}")

@cli.command()
def reindex():
    """Reindex all documents"""
    db = KaiDatabase()
    search_engine = VectorSearch()
    search_engine.index_all_from_db(db)
    click.echo("✓ Reindexing complete")

if __name__ == '__main__':
    cli()
```

**Deliverables Week 11-12**:
- [x] Qdrant vector database configured
- [x] All markdown files indexed with embeddings
- [x] CLI search interface functional
- [x] Semantic search working (finds "AI agents" when searching "autonomous systems")

---

## Phase 6: Week 13-14 - Sync Automation & Testing

### Automated Sync
```python
# sync/scheduler.py
import schedule
import time
from storage.db import KaiDatabase
from connectors.api.github import GitHubConnector
from connectors.api.youtube import YouTubeConnector
from connectors.getgather.goodreads import GoodreadsConnector
from connectors.custom.pdf_indexer import PDFIndexer
from pipeline.markdown_generator import MarkdownGenerator
from search.vector_search import VectorSearch

def sync_github():
    db = KaiDatabase()
    connector = GitHubConnector()
    connector.sync(db, "your-username")
    print("✓ GitHub synced")

def sync_youtube():
    db = KaiDatabase()
    connector = YouTubeConnector()
    connector.sync(db, "your-channel-id")
    print("✓ YouTube synced")

def sync_goodreads():
    db = KaiDatabase()
    connector = GoodreadsConnector()
    connector.sync(db)
    print("✓ Goodreads synced")

def process_new_items():
    db = KaiDatabase()
    generator = MarkdownGenerator("~/kai-vault")
    generator.process_batch(db)
    print("✓ Markdown generated")

def reindex():
    db = KaiDatabase()
    search = VectorSearch()
    search.index_all_from_db(db)
    print("✓ Vector DB updated")

# Schedule jobs
schedule.every().day.at("02:00").do(sync_github)
schedule.every().day.at("03:00").do(sync_youtube)
schedule.every().day.at("04:00").do(sync_goodreads)
schedule.every().day.at("05:00").do(process_new_items)
schedule.every().day.at("06:00").do(reindex)

# Run scheduler
while True:
    schedule.run_pending()
    time.sleep(60)
```

### Crontab Setup (Alternative)
```bash
# Install as cron jobs
crontab -e

# Add these lines:
0 2 * * * /path/to/kai/venv/bin/python /path/to/kai/cli/search_cli.py sync github
0 3 * * * /path/to/kai/venv/bin/python /path/to/kai/cli/search_cli.py sync youtube
0 4 * * * /path/to/kai/venv/bin/python /path/to/kai/cli/search_cli.py sync goodreads
0 5 * * * /path/to/kai/venv/bin/python /path/to/kai/cli/search_cli.py process
0 6 * * * /path/to/kai/venv/bin/python /path/to/kai/cli/search_cli.py reindex
```

### Testing
```python
# tests/test_pipeline.py
import pytest
from storage.db import KaiDatabase
from pipeline.markdown_generator import MarkdownGenerator
from search.vector_search import VectorSearch

def test_github_connector():
    """Test GitHub connector"""
    db = KaiDatabase(":memory:")
    connector = GitHubConnector()
    count = connector.sync(db, "test-user")
    assert count > 0

def test_markdown_generation():
    """Test markdown generation"""
    generator = MarkdownGenerator("/tmp/test-vault")
    item = {
        "title": "Test Article",
        "platform": "github",
        "url": "https://github.com/test",
        "description": "AI agent test"
    }
    markdown, tags, category = generator.generate(item)
    assert "Test Article" in markdown
    assert len(tags) > 0

def test_vector_search():
    """Test semantic search"""
    search = VectorSearch("./test_qdrant")
    search.index_document(
        "test_1",
        "AI agents are autonomous systems",
        {"title": "Test", "source": "test"}
    )
    results = search.search("autonomous agents")
    assert len(results) > 0
    assert results[0]['score'] > 0.5

# Run tests
pytest tests/
```

**Deliverables Week 13-14**:
- [x] Automated sync working (cron or schedule)
- [x] All 5 sources syncing daily
- [x] End-to-end pipeline tested
- [x] CLI functional and documented
- [x] README with setup instructions

---

## MVP Success Criteria Checklist

### Data Collection
- [x] GitHub stars connector working
- [x] YouTube playlists connector working
- [x] Goodreads connector via GetGather
- [x] PDF indexing functional
- [ ] LinkedIn scraper working (or manual fallback documented)

### Data Processing
- [x] SQLite database storing raw data
- [x] Markdown export pipeline functional
- [x] Files appearing in Obsidian vault with frontmatter
- [x] Tags auto-generated
- [x] Categories assigned

### Search
- [x] Qdrant vector database configured
- [x] All documents indexed with embeddings
- [x] Semantic search returning relevant results
- [x] CLI search interface working
- [x] Query time < 3 seconds

### Automation
- [x] Daily sync scheduled
- [x] Incremental updates (don't re-fetch existing items)
- [x] Error handling and logging
- [x] Sync status tracking

### User Experience
- [x] Zero manual data entry required
- [x] Search finds relevant content across all sources
- [x] New bookmarks appear in Obsidian within 24 hours
- [x] Can query "topic X from last month" and get results

---

## MVP Launch Checklist

### Week 14: Final Testing & Documentation

**Day 1-2: End-to-End Testing**
- [ ] Sync all 5 sources from scratch
- [ ] Verify markdown files in Obsidian
- [ ] Test semantic search with 10+ queries
- [ ] Verify search finds items from all sources
- [ ] Test incremental sync (add new bookmark, verify next day)

**Day 3-4: Documentation**
```markdown
# Kai - Personal Knowledge Management System

## Quick Start

### Installation
```bash
git clone https://github.com/your-username/kai.git
cd kai
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Configuration
Create `.env` file:
```
GITHUB_TOKEN=your_token_here
YOUTUBE_API_KEY=your_key_here
GOODREADS_EMAIL=your_email
GOODREADS_PASSWORD=your_password
OBSIDIAN_VAULT_PATH=/path/to/vault
```

### First Sync
```bash
# Sync all sources
python cli/search_cli.py sync github
python cli/search_cli.py sync youtube
python cli/search_cli.py sync goodreads

# Generate markdown
python cli/search_cli.py process

# Index for search
python cli/search_cli.py reindex
```

### Search
```bash
# Semantic search
python cli/search_cli.py search "AI agents and autonomous systems"

# Filter by source
python cli/search_cli.py search "machine learning" --source github

# More results
python cli/search_cli.py search "vector databases" --top-k 20
```

### Automated Sync
```bash
# Setup cron jobs (runs daily at 2-6am)
crontab -e
# Add lines from sync/crontab.txt
```

## Features
- ✅ 5 data sources (GitHub, YouTube, Goodreads, PDFs, LinkedIn*)
- ✅ Semantic search across all sources
- ✅ Obsidian integration (markdown export)
- ✅ Local-first (privacy-focused)
- ✅ Automated daily sync
- ✅ Zero manual data entry

*LinkedIn requires manual setup due to scraping risks

## Roadmap
- Phase 2: Knowledge graph visualization
- Phase 2: Context-aware recommendations
- Phase 2: Obsidian plugin
- Phase 3: Amazon wishlists, Substack
- Phase 3: Mobile access
```

**Day 5: Demo Video**
- Record 5-minute demo showing:
  1. Bookmarking on GitHub
  2. Next day, item appears in Obsidian
  3. Search query finding it
  4. Cross-platform search results

---

## MVP Launch Strategy

### Week 15: Soft Launch

**Target Audience**: Early adopters, developers

**Channels**:
1. **GitHub**: Open-source repository, detailed README
2. **Dev.to**: "I built a local-first knowledge base" article
3. **Hacker News**: Show HN post
4. **r/ObsidianMD**: Obsidian community showcase
5. **Personal network**: Share with 10 tech-savvy friends

**Success Metrics**:
- 100 GitHub stars in first month
- 10 active users (not just clones)
- 5 feature requests / bug reports
- 1 external contribution

**Feedback Collection**:
- GitHub Discussions for feature requests
- Anonymous feedback form
- 1-on-1 interviews with 5 users

---

## MVP Timeline Summary

| Week | Focus | Deliverables |
|------|-------|--------------|
| 1-2 | Foundation | Dev env, Obsidian, SQLite |
| 3 | GitHub | API connector, tests |
| 4 | Goodreads | GetGather integration |
| 5 | YouTube | API connector |
| 6 | LinkedIn | Scraper (stealth) |
| 7-8 | PDFs | Indexing pipeline |
| 9-10 | Markdown | Export to Obsidian |
| 11-12 | Search | Vector DB, semantic search |
| 13-14 | Automation | Cron, testing, polish |

**Total**: 14 weeks to MVP launch

---

## Risk Mitigation During MVP

### If LinkedIn Scraper Fails
**Trigger**: Account banned, high detection rate

**Fallback Plan**:
1. Document manual CSV export process
2. Build CSV import connector
3. Remove LinkedIn from MVP features
4. Add to Phase 2 with proper auth flow research

### If YouTube API Not Approved
**Trigger**: 2 weeks with no approval

**Fallback Plan**:
1. Use public playlist scraping
2. Limit to public playlists only
3. Continue API application in background
4. Swap when approved

### If Vector Search Performance Poor
**Trigger**: Query time > 5 seconds

**Optimization Plan**:
1. Reduce chunk size
2. Implement result caching
3. Pre-compute common queries
4. Consider Milvus migration

---

## Post-MVP Roadmap

### Phase 2 Features (Week 15-26)
- Knowledge graph visualization
- Context-aware surfacing
- Obsidian plugin (TypeScript)
- Amazon wishlists scraper
- Substack subscriptions scraper

### Phase 3 Features (Week 27-36)
- Mobile read-only access
- Web UI
- Team collaboration features
- Agentic discovery

**But First**: Validate MVP with real users before building more features!

---

This MVP implementation guide provides a concrete, week-by-week roadmap to building a functional personal knowledge management system in 14 weeks. Focus on shipping and learning, not perfection.

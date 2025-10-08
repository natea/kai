# Kai MVP Implementation Guide: ArchiveBox Integration

**Quick Start:** 8-10 day implementation plan using ArchiveBox as foundation

---

## Prerequisites

### Required Tools
- Docker & Docker Compose
- Node.js 18+ & npm
- PostgreSQL 14+
- OpenAI or Claude API key
- Git

### Optional (for advanced features)
- Pinecone account (vector search)
- Gmail API credentials (email ingestion)
- Obsidian vault (testing exports)

---

## Day-by-Day Implementation Plan

### Day 1: ArchiveBox Setup & Validation (8 hours)

#### Morning (4 hours): Deploy ArchiveBox

```bash
# 1. Create project structure
mkdir -p kai-mvp/{backend,frontend,archivebox-data}
cd kai-mvp

# 2. Create docker-compose.yml
cat > docker-compose.yml <<EOF
version: '3.8'

services:
  archivebox:
    image: archivebox/archivebox:latest
    ports:
      - "8000:8000"
    volumes:
      - ./archivebox-data:/data
    environment:
      - ALLOWED_HOSTS=*
      - MEDIA_MAX_SIZE=750m
      - TIMEOUT=120
      - CHECK_SSL_VALIDITY=False
    command: server 0.0.0.0:8000

  postgres:
    image: postgres:14
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=kai
      - POSTGRES_USER=kai
      - POSTGRES_PASSWORD=kai_dev_password
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
EOF

# 3. Start services
docker-compose up -d

# 4. Initialize ArchiveBox
docker-compose exec archivebox archivebox init
docker-compose exec archivebox archivebox manage createsuperuser
```

#### Afternoon (4 hours): Test Ingestion

```bash
# Test different ingestion methods

# 1. Single URL
docker-compose exec archivebox archivebox add 'https://news.ycombinator.com'

# 2. Batch URLs
cat > test-urls.txt <<EOF
https://github.com/trending
https://arxiv.org/list/cs.AI/recent
https://www.producthunt.com
EOF

cat test-urls.txt | docker-compose exec -T archivebox archivebox add

# 3. Test browser extension
# - Navigate to http://localhost:8000
# - Login with superuser credentials
# - Install ArchiveBox extension in Chrome/Firefox
# - Test saving a page

# 4. Verify data structure
ls -la archivebox-data/archive/
```

**Validation Checklist:**
- [ ] ArchiveBox UI accessible at http://localhost:8000
- [ ] Can ingest URLs via CLI
- [ ] Can ingest URLs via web UI
- [ ] Browser extension functional
- [ ] Content extracted (HTML, screenshot, PDF)
- [ ] Search working in UI

---

### Day 2: Backend Integration Layer (8 hours)

#### Setup Node.js Backend

```bash
cd backend
npm init -y

# Install dependencies
npm install express cors dotenv axios child_process pg
npm install --save-dev @types/node @types/express typescript tsx
npm install --save-dev nodemon

# Initialize TypeScript
npx tsc --init
```

#### Create ArchiveBox Adapter

```typescript
// backend/src/adapters/archivebox.adapter.ts

import { exec } from 'child_process';
import { promisify } from 'util';
import axios from 'axios';

const execAsync = promisify(exec);

export interface Archive {
  id: string;
  url: string;
  timestamp: string;
  title: string;
  content: string;
  tags: string[];
  status: 'queued' | 'processing' | 'completed' | 'failed';
}

export class ArchiveBoxAdapter {
  private baseUrl: string;
  private dockerContainer: string;

  constructor(
    baseUrl = 'http://localhost:8000',
    dockerContainer = 'archivebox'
  ) {
    this.baseUrl = baseUrl;
    this.dockerContainer = dockerContainer;
  }

  /**
   * Add URL to ArchiveBox for ingestion
   */
  async ingest(url: string): Promise<Archive> {
    try {
      // Use CLI for reliable ingestion
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} archivebox add '${url}' --extract`
      );

      // Parse response
      const timestampMatch = stdout.match(/\[(\d{13})\]/);
      const timestamp = timestampMatch ? timestampMatch[1] : Date.now().toString();

      // Fetch archive details
      const archive = await this.getArchiveByTimestamp(timestamp);
      return archive;
    } catch (error) {
      throw new Error(`Failed to ingest URL: ${error.message}`);
    }
  }

  /**
   * Get archive details by timestamp
   */
  async getArchiveByTimestamp(timestamp: string): Promise<Archive> {
    const archivePath = `archivebox-data/archive/${timestamp}`;

    try {
      // Read index.json
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} cat /data/archive/${timestamp}/index.json`
      );

      const data = JSON.parse(stdout);

      // Extract text content
      const content = await this.extractContent(timestamp);

      return {
        id: timestamp,
        url: data.url,
        timestamp: data.timestamp,
        title: data.title || data.url,
        content,
        tags: data.tags || [],
        status: 'completed'
      };
    } catch (error) {
      throw new Error(`Failed to fetch archive: ${error.message}`);
    }
  }

  /**
   * Extract text content from archive
   */
  private async extractContent(timestamp: string): Promise<string> {
    try {
      // Try readability output first
      const { stdout: readability } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} cat /data/archive/${timestamp}/readability/content.txt`
      ).catch(() => ({ stdout: '' }));

      if (readability) return readability;

      // Fallback to article text
      const { stdout: article } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} cat /data/archive/${timestamp}/article.txt`
      ).catch(() => ({ stdout: '' }));

      return article;
    } catch {
      return '';
    }
  }

  /**
   * Search archives
   */
  async search(query: string): Promise<Archive[]> {
    try {
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} archivebox list --json --filter-type=search --filter="${query}"`
      );

      const results = JSON.parse(stdout);
      return results.map(r => ({
        id: r.timestamp,
        url: r.url,
        timestamp: r.timestamp,
        title: r.title,
        content: '',
        tags: r.tags || [],
        status: 'completed'
      }));
    } catch (error) {
      throw new Error(`Search failed: ${error.message}`);
    }
  }

  /**
   * Get all archives with pagination
   */
  async listArchives(limit = 50, offset = 0): Promise<Archive[]> {
    try {
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} archivebox list --json --limit=${limit} --offset=${offset}`
      );

      const results = JSON.parse(stdout);
      return results.map(r => ({
        id: r.timestamp,
        url: r.url,
        timestamp: r.timestamp,
        title: r.title,
        content: '',
        tags: r.tags || [],
        status: 'completed'
      }));
    } catch (error) {
      throw new Error(`Failed to list archives: ${error.message}`);
    }
  }

  /**
   * Export archive data
   */
  async exportArchive(timestamp: string): Promise<{
    html: string;
    markdown: string;
    pdf: Buffer | null;
    screenshot: Buffer | null;
  }> {
    const basePath = `/data/archive/${timestamp}`;

    const [html, markdown, pdf, screenshot] = await Promise.all([
      this.readFile(`${basePath}/index.html`),
      this.extractContent(timestamp),
      this.readFileBinary(`${basePath}/output.pdf`),
      this.readFileBinary(`${basePath}/screenshot.png`)
    ]);

    return { html, markdown, pdf, screenshot };
  }

  private async readFile(path: string): Promise<string> {
    try {
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} cat ${path}`
      );
      return stdout;
    } catch {
      return '';
    }
  }

  private async readFileBinary(path: string): Promise<Buffer | null> {
    try {
      const { stdout } = await execAsync(
        `docker-compose exec -T ${this.dockerContainer} base64 ${path}`
      );
      return Buffer.from(stdout, 'base64');
    } catch {
      return null;
    }
  }
}
```

#### Create Express API

```typescript
// backend/src/index.ts

import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import { ArchiveBoxAdapter } from './adapters/archivebox.adapter';

dotenv.config();

const app = express();
const archiveBox = new ArchiveBoxAdapter();

app.use(cors());
app.use(express.json());

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Ingest URL
app.post('/api/resources', async (req, res) => {
  try {
    const { url } = req.body;

    if (!url) {
      return res.status(400).json({ error: 'URL is required' });
    }

    const archive = await archiveBox.ingest(url);
    res.json({ success: true, data: archive });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// List resources
app.get('/api/resources', async (req, res) => {
  try {
    const limit = parseInt(req.query.limit as string) || 50;
    const offset = parseInt(req.query.offset as string) || 0;

    const archives = await archiveBox.listArchives(limit, offset);
    res.json({ success: true, data: archives });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Search resources
app.get('/api/resources/search', async (req, res) => {
  try {
    const query = req.query.q as string;

    if (!query) {
      return res.status(400).json({ error: 'Query parameter q is required' });
    }

    const results = await archiveBox.search(query);
    res.json({ success: true, data: results });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Get single resource
app.get('/api/resources/:id', async (req, res) => {
  try {
    const archive = await archiveBox.getArchiveByTimestamp(req.params.id);
    res.json({ success: true, data: archive });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

const PORT = process.env.PORT || 3001;

app.listen(PORT, () => {
  console.log(`Kai backend running on port ${PORT}`);
});
```

**Test Backend:**
```bash
# Start development server
npm run dev

# Test endpoints
curl -X POST http://localhost:3001/api/resources \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'

curl http://localhost:3001/api/resources
```

---

### Day 3: AI Integration Setup (8 hours)

#### Install AI Dependencies

```bash
npm install openai @pinecone-database/pinecone
```

#### Create AI Service

```typescript
// backend/src/services/ai.service.ts

import OpenAI from 'openai';
import { Pinecone } from '@pinecone-database/pinecone';

export interface TopicGroup {
  id: string;
  name: string;
  description: string;
  resourceIds: string[];
  confidence: number;
}

export class AIService {
  private openai: OpenAI;
  private pinecone: Pinecone;
  private indexName = 'kai-resources';

  constructor() {
    this.openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
    this.pinecone = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
  }

  /**
   * Generate embedding for content
   */
  async embedContent(content: string): Promise<number[]> {
    const response = await this.openai.embeddings.create({
      model: 'text-embedding-3-small',
      input: content.slice(0, 8000) // Limit to model context
    });

    return response.data[0].embedding;
  }

  /**
   * Generate tags for content using LLM
   */
  async generateTags(title: string, content: string): Promise<string[]> {
    const prompt = `Analyze this content and generate 3-5 relevant tags.

Title: ${title}

Content: ${content.slice(0, 2000)}

Return ONLY a JSON array of tags, like: ["tag1", "tag2", "tag3"]`;

    const response = await this.openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [{ role: 'user', content: prompt }],
      temperature: 0.3,
      max_tokens: 100
    });

    try {
      const tags = JSON.parse(response.choices[0].message.content);
      return Array.isArray(tags) ? tags : [];
    } catch {
      return [];
    }
  }

  /**
   * Group resources by topic using clustering
   */
  async groupByTopic(
    resources: Array<{ id: string; title: string; content: string }>
  ): Promise<TopicGroup[]> {
    // Simple LLM-based grouping for MVP
    const resourceSummaries = resources.map(r =>
      `ID: ${r.id}\nTitle: ${r.title}\nContent: ${r.content.slice(0, 500)}`
    ).join('\n\n---\n\n');

    const prompt = `Analyze these resources and group them into 3-7 topics.

Resources:
${resourceSummaries}

Return a JSON array of topic groups with this structure:
[
  {
    "name": "Topic Name",
    "description": "Brief description",
    "resourceIds": ["id1", "id2"],
    "confidence": 0.85
  }
]`;

    const response = await this.openai.chat.completions.create({
      model: 'gpt-4',
      messages: [{ role: 'user', content: prompt }],
      temperature: 0.5,
      max_tokens: 2000
    });

    try {
      const groups = JSON.parse(response.choices[0].message.content);
      return groups.map((g, i) => ({ id: `group-${i}`, ...g }));
    } catch {
      return [];
    }
  }

  /**
   * Semantic search using vector similarity
   */
  async semanticSearch(
    query: string,
    topK = 10
  ): Promise<Array<{ id: string; score: number }>> {
    // Generate query embedding
    const queryEmbedding = await this.embedContent(query);

    // Search Pinecone
    const index = this.pinecone.index(this.indexName);
    const results = await index.query({
      vector: queryEmbedding,
      topK,
      includeMetadata: true
    });

    return results.matches.map(match => ({
      id: match.id,
      score: match.score
    }));
  }

  /**
   * Store resource embedding in vector DB
   */
  async storeEmbedding(
    resourceId: string,
    embedding: number[],
    metadata: { url: string; title: string; tags: string[] }
  ): Promise<void> {
    const index = this.pinecone.index(this.indexName);
    await index.upsert([
      {
        id: resourceId,
        values: embedding,
        metadata
      }
    ]);
  }
}
```

**Test AI Service:**
```typescript
// backend/src/test-ai.ts

import { AIService } from './services/ai.service';

async function test() {
  const ai = new AIService();

  // Test embedding
  const embedding = await ai.embedContent('Machine learning is fascinating');
  console.log('Embedding length:', embedding.length);

  // Test tag generation
  const tags = await ai.generateTags(
    'Introduction to Neural Networks',
    'Neural networks are computing systems inspired by biological neural networks...'
  );
  console.log('Generated tags:', tags);
}

test();
```

---

### Days 4-6: Core Features (24 hours total)

#### Day 4: Enhanced Ingestion Pipeline

**Add Email Ingestion:**
```typescript
// backend/src/services/email.service.ts

import { gmail_v1, google } from 'googleapis';

export class EmailService {
  private gmail: gmail_v1.Gmail;

  constructor(credentials: any) {
    const auth = new google.auth.OAuth2(
      credentials.clientId,
      credentials.clientSecret,
      credentials.redirectUri
    );
    auth.setCredentials({ refresh_token: credentials.refreshToken });

    this.gmail = google.gmail({ version: 'v1', auth });
  }

  async fetchUnreadEmails(): Promise<Array<{ url: string; subject: string }>> {
    const response = await this.gmail.users.messages.list({
      userId: 'me',
      q: 'is:unread',
      maxResults: 50
    });

    const messages = response.data.messages || [];
    const emails = [];

    for (const message of messages) {
      const email = await this.gmail.users.messages.get({
        userId: 'me',
        id: message.id
      });

      // Extract URLs from email body
      const body = this.getEmailBody(email.data);
      const urls = this.extractUrls(body);

      emails.push({
        messageId: message.id,
        subject: this.getHeader(email.data, 'Subject'),
        urls
      });
    }

    return emails.flatMap(e =>
      e.urls.map(url => ({ url, subject: e.subject }))
    );
  }

  private getHeader(message: any, name: string): string {
    const header = message.payload.headers.find(
      h => h.name.toLowerCase() === name.toLowerCase()
    );
    return header?.value || '';
  }

  private getEmailBody(message: any): string {
    // Extract plain text body
    // Implementation details...
    return '';
  }

  private extractUrls(text: string): string[] {
    const urlRegex = /https?:\/\/[^\s<]+/g;
    return text.match(urlRegex) || [];
  }
}
```

#### Day 5: Obsidian Export

```typescript
// backend/src/services/export.service.ts

import { Archive } from '../adapters/archivebox.adapter';
import * as fs from 'fs/promises';
import * as path from 'path';

export class ExportService {
  /**
   * Export resources to Obsidian vault format
   */
  async toObsidian(
    resources: Archive[],
    outputPath: string
  ): Promise<string> {
    const vaultPath = path.join(outputPath, 'Kai-Vault');
    await fs.mkdir(vaultPath, { recursive: true });

    // Create index file
    const indexContent = this.generateIndexMarkdown(resources);
    await fs.writeFile(
      path.join(vaultPath, 'INDEX.md'),
      indexContent
    );

    // Create individual resource files
    for (const resource of resources) {
      const markdown = this.resourceToMarkdown(resource);
      const filename = this.sanitizeFilename(resource.title) + '.md';
      await fs.writeFile(
        path.join(vaultPath, filename),
        markdown
      );
    }

    // Create topics folder
    await fs.mkdir(path.join(vaultPath, 'Topics'), { recursive: true });

    return vaultPath;
  }

  private generateIndexMarkdown(resources: Archive[]): string {
    let md = '# Kai Resource Index\n\n';
    md += `Generated: ${new Date().toISOString()}\n\n`;
    md += `Total Resources: ${resources.length}\n\n`;
    md += '## Resources\n\n';

    for (const r of resources) {
      const filename = this.sanitizeFilename(r.title);
      md += `- [[${filename}]] - ${r.url}\n`;
    }

    return md;
  }

  private resourceToMarkdown(resource: Archive): string {
    let md = `# ${resource.title}\n\n`;
    md += `**URL:** ${resource.url}\n`;
    md += `**Saved:** ${new Date(parseInt(resource.timestamp)).toISOString()}\n`;
    md += `**Tags:** ${resource.tags.map(t => `#${t}`).join(' ')}\n\n`;
    md += '---\n\n';
    md += resource.content;

    return md;
  }

  private sanitizeFilename(title: string): string {
    return title
      .replace(/[^a-z0-9]/gi, '-')
      .replace(/-+/g, '-')
      .slice(0, 100);
  }
}
```

#### Day 6: Topic Grouping UI

**Create enhanced API endpoint:**
```typescript
// backend/src/routes/topics.routes.ts

import express from 'express';
import { AIService } from '../services/ai.service';
import { ArchiveBoxAdapter } from '../adapters/archivebox.adapter';

const router = express.Router();
const ai = new AIService();
const archiveBox = new ArchiveBoxAdapter();

// Get topic groups
router.get('/api/topics', async (req, res) => {
  try {
    const archives = await archiveBox.listArchives(100);

    const groups = await ai.groupByTopic(
      archives.map(a => ({
        id: a.id,
        title: a.title,
        content: a.content
      }))
    );

    res.json({ success: true, data: groups });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

export default router;
```

---

### Days 7-8: Frontend & Polish (16 hours)

#### Simple Next.js Frontend

```bash
npx create-next-app@latest frontend --typescript --tailwind
cd frontend
npm install axios swr
```

```typescript
// frontend/src/app/page.tsx

'use client';

import { useState } from 'react';
import useSWR from 'swr';
import axios from 'axios';

const fetcher = (url: string) => axios.get(url).then(res => res.data.data);

export default function Home() {
  const [url, setUrl] = useState('');
  const [loading, setLoading] = useState(false);

  const { data: resources, mutate } = useSWR(
    'http://localhost:3001/api/resources',
    fetcher
  );

  const { data: topics } = useSWR(
    'http://localhost:3001/api/topics',
    fetcher
  );

  const handleAddResource = async () => {
    setLoading(true);
    try {
      await axios.post('http://localhost:3001/api/resources', { url });
      setUrl('');
      mutate(); // Refresh list
    } catch (error) {
      alert('Failed to add resource');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">Kai - Resource Aggregator</h1>

      {/* Add Resource Form */}
      <div className="mb-8 flex gap-4">
        <input
          type="url"
          value={url}
          onChange={(e) => setUrl(e.target.value)}
          placeholder="Enter URL to save..."
          className="flex-1 px-4 py-2 border rounded"
        />
        <button
          onClick={handleAddResource}
          disabled={loading}
          className="px-6 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:opacity-50"
        >
          {loading ? 'Adding...' : 'Add Resource'}
        </button>
      </div>

      {/* Topic Groups */}
      {topics && (
        <div className="mb-8">
          <h2 className="text-2xl font-bold mb-4">Topics</h2>
          <div className="grid grid-cols-3 gap-4">
            {topics.map(topic => (
              <div key={topic.id} className="border rounded p-4">
                <h3 className="font-bold">{topic.name}</h3>
                <p className="text-sm text-gray-600">{topic.description}</p>
                <p className="text-xs mt-2">{topic.resourceIds.length} resources</p>
              </div>
            ))}
          </div>
        </div>
      )}

      {/* Resource List */}
      <div>
        <h2 className="text-2xl font-bold mb-4">Resources</h2>
        <div className="space-y-2">
          {resources?.map(resource => (
            <div key={resource.id} className="border rounded p-4">
              <h3 className="font-bold">{resource.title}</h3>
              <a
                href={resource.url}
                target="_blank"
                rel="noopener noreferrer"
                className="text-blue-500 text-sm"
              >
                {resource.url}
              </a>
              <div className="mt-2">
                {resource.tags.map(tag => (
                  <span
                    key={tag}
                    className="inline-block bg-gray-200 rounded px-2 py-1 text-xs mr-2"
                  >
                    {tag}
                  </span>
                ))}
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

## Success Metrics

### Day 3 Checkpoint
- [ ] Can ingest 50+ URLs without errors
- [ ] Topic grouping accuracy >70%
- [ ] Average ingestion time <5 seconds
- [ ] AI tag generation working

### Day 6 Checkpoint
- [ ] Email import functional
- [ ] Obsidian export creates valid vault
- [ ] Frontend displays resources
- [ ] Search returns relevant results

### Final MVP (Day 10)
- [ ] 100+ URLs ingested successfully
- [ ] 5+ topic groups generated
- [ ] Browser extension saves resources
- [ ] Export to Obsidian works
- [ ] Semantic search functional
- [ ] <2 second average response time

---

## Troubleshooting

### ArchiveBox Issues

**Problem:** Docker container exits immediately
```bash
# Check logs
docker-compose logs archivebox

# Common fix: permissions
sudo chown -R $USER:$USER archivebox-data
```

**Problem:** Ingestion timeout
```bash
# Increase timeout in docker-compose.yml
environment:
  - TIMEOUT=300  # 5 minutes
```

### AI Integration Issues

**Problem:** OpenAI rate limits
```bash
# Implement exponential backoff
# Use GPT-3.5 instead of GPT-4 for tags
# Cache embeddings to reduce API calls
```

**Problem:** Pinecone quota exceeded
```bash
# Use free tier (100k vectors)
# Implement local vector search with Chroma
# Or use pgvector in PostgreSQL
```

---

## Next Steps After MVP

1. **User Authentication** (2-3 days)
   - JWT-based auth
   - Multi-user support
   - API key management

2. **Advanced Search** (2-3 days)
   - Hybrid keyword + semantic search
   - Filters by date, tags, topics
   - Saved searches

3. **Collaboration** (3-5 days)
   - Share resources
   - Team workspaces
   - Collaborative tagging

4. **Mobile App** (5-10 days)
   - React Native
   - Share extension
   - Offline mode

---

## Resources

- [ArchiveBox Documentation](https://github.com/ArchiveBox/ArchiveBox/wiki)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Pinecone Quickstart](https://docs.pinecone.io/docs/quickstart)
- [Next.js Documentation](https://nextjs.org/docs)

---

**Questions?** Check `/docs/tool-analysis-report.md` for detailed rationale.

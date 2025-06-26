<h2>🚀 Production PostgreSQL Setup with Drizzle ORM</h2>
<p>This page outlines how to deploy your application in <strong>production environments</strong>, using Drizzle ORM and <code inline="">drizzle-kit</code>, with one-click compatibility for:</p>
<ul>
<li>
<p>✅ <strong>Neon (serverless Postgres)</strong></p>
</li>
<li>
<p>✅ <strong>Self-hosted Postgres (VPS)</strong></p>
</li>
<li>
<p>✅ <strong>Docker-hosted Postgres</strong></p>
</li>
<li>
<p>✅ <strong>Cloud Postgres (AWS RDS, Supabase, Railway, etc.)</strong></p>
</li>
</ul>
<hr>
<h3>1. Default Setup: Neon (Production Ready)</h3>
<p>A strong choice for most hosted scenarios:</p>
<h4><code inline="">.env.production</code></h4>
<pre><code class="language-env">DATABASE_URL=postgresql://user:pass@ep-XXXX.neon.tech/dbname?sslmode=require
</code></pre>
<h4>Drizzle Connection</h4>
<pre><code class="language-ts">import { drizzle } from 'drizzle-orm/neon-http';
import { neon } from '@neondatabase/serverless';
import ws from 'ws';

neonConfig.webSocketConstructor = ws; // required for serverless environments
const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle({ client: sql });
</code></pre>
<h4>Apply Schema</h4>
<pre><code class="language-bash">pnpm drizzle-kit push
# or
pnpm drizzle-kit generate &amp;&amp; pnpm drizzle-kit migrate
</code></pre>
<p>This config uses the Neon serverless HTTP driver for low-latency, serverless &amp; edge compatibility (<a href="https://neon.com/docs/guides/drizzle?utm_source=chatgpt.com" title="Connect from Drizzle to Neon - Neon Docs">neon.com</a>, <a href="https://www.reddit.com/r/PostgreSQL/comments/1e562q1?utm_source=chatgpt.com" title="What are the pros of Neon bs Supabase, so far, Neon and DrizzleORM, ARE AWEFUL to work with">reddit.com</a>, <a href="https://orm.drizzle.team/learn/tutorials/drizzle-with-neon?utm_source=chatgpt.com" title="Drizzle ORM - Drizzle with Neon Postgres">orm.drizzle.team</a>).</p>
<hr>
<h3>2. Self-Hosted Postgres on VPS</h3>
<p>Perfect for full control or compliance needs.</p>
<h4>Install and Setup</h4>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt install -y postgresql
sudo -u postgres psql -c "CREATE USER produser WITH ENCRYPTED PASSWORD 'prodpass'; CREATE DATABASE proddb OWNER produser;"
</code></pre>
<h4>Configure Remote Access</h4>
<ul>
<li>
<p>Edit <code inline="">listen_addresses='*'</code> in <code inline="">postgresql.conf</code></p>
</li>
<li>
<p>Add <code inline="">host all all 0.0.0.0/0 md5</code> in <code inline="">pg_hba.conf</code></p>
</li>
<li>
<p>Restart Postgres.</p>
</li>
</ul>
<h4><code inline="">.env.production</code></h4>
<pre><code class="language-env">DATABASE_URL=postgresql://produser:prodpass@VPS_IP:5432/proddb
</code></pre>
<h4>Drizzle Runtime</h4>
<pre><code class="language-ts">import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool);
</code></pre>
<hr>
<h3>3. Docker-Hosted Postgres</h3>
<p>Great for containerized production.</p>
<h4><code inline="">docker-compose.prod.yml</code></h4>
<pre><code class="language-yaml">version: '3.8'
services:
  db:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: proddb
      POSTGRES_USER: produser
      POSTGRES_PASSWORD: prodpass
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend

  app:
    build: .
    env_file: .env.production
    depends_on:
      - db
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
</code></pre>
<h4>Deploy</h4>
<pre><code class="language-bash">docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
</code></pre>
<h4><code inline="">.env.production</code></h4>
<pre><code class="language-env">DATABASE_URL=postgresql://produser:prodpass@db:5432/proddb
</code></pre>
<p>Run migrations before container startup (<a href="https://github.com/neondatabase/cloudflare-drizzle-neon?utm_source=chatgpt.com" title="GitHub - neondatabase/cloudflare-drizzle-neon: Example API using Cloudflare Workers, Drizzle ORM and Neon">github.com</a>).</p>
<hr>
<h3>4. Cloud Postgres: RDS, Supabase, Railway</h3>
<p>Managed Postgres with full uptime guarantees.</p>
<h4>Setup</h4>
<ol>
<li>
<p>Provision instance, allow access from your app server.</p>
</li>
<li>
<p>Copy endpoint.</p>
</li>
</ol>
<h4><code inline="">.env.production</code></h4>
<pre><code class="language-env">DATABASE_URL=postgresql://produser:prodpass@your-rds-endpoint.amazonaws.com:5432/proddb?sslmode=require
</code></pre>
<p>Connect using the same Drizzle setup as VPS/Docker.</p>
<hr>
<h3>5. Drizzle + drizzle-kit Configuration</h3>
<p>Create <code inline="">drizzle.config.ts</code>:</p>
<pre><code class="language-ts">import type { Config } from "drizzle-kit";
import 'dotenv/config';

export default {
  schema: "./lib/schema.ts",
  out: "./drizzle/migrations",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
  strict: true,
} satisfies Config;
</code></pre>
<h4>Add DB Scripts in <code inline="">package.json</code></h4>
<pre><code class="language-json">"scripts": {
  "db:push": "drizzle-kit push",
  "db:migrate": "drizzle-kit migrate"
}
</code></pre>
<p>Run in CI or pre-deploy:</p>
<pre><code class="language-bash">pnpm db:push
# or
pnpm db:migrate
</code></pre>
<hr>
<h3>6. (Optional) Pre-Deploy Connection Check</h3>
<p>Create <code inline="">scripts/db-check.ts</code>:</p>
<pre><code class="language-ts">#!/usr/bin/env tsx
import { Pool } from "pg";
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
pool.query("SELECT 1")
  .then(() =&gt; console.log("✅ DB connection OK"))
  .catch(err =&gt; { console.error("❌ DB connection failed", err); process.exit(1); })
  .finally(() =&gt; pool.end());
</code></pre>
<p>Run this in CI/CD before deployment.</p>
<hr>
<h3>7. Troubleshooting Guide</h3>

Symptom | Potential Fix
-- | --
ECONNREFUSED | DB offline or wrong host/port
SSL errors | Add ?sslmode=require
Auth failed | Verify credentials and roles
Docker db down | Check docker-compose ps and logs


<hr>
<h3>🚧 Next Enhancements</h3>
<ul>
<li>
<p>✅ Add GitHub Action to run <code inline="">db:push</code> on merge to <code inline="">main</code></p>
</li>
<li>
<p>✅ Create pre-deploy health check step</p>
</li>
<li>
<p>✅ Add support for high availability (PgBouncer, read replicas)</p>
</li>
<li>
<p>✅ Add automated backups</p>
</li>
</ul>
<hr>
<p>Let me know if you'd like me to provide:</p>
<ul>
<li>
<p>A GitHub Actions workflow snippet for auto-migrations</p>
</li>
<li>
<p>A refined <code inline="">docker-compose.prod.yml</code></p>
</li>
<li>
<p>Or CI/CD integration examples</p>
</li>
</ul>
<p>Happy to help you level up!</p></body></html>Here’s a fully optimized **GitHub Wiki** version of your production-ready guide. You can paste this directly into your project’s wiki.

---

## 🚀 Production PostgreSQL Setup with Drizzle ORM

This page outlines how to deploy your application in **production environments**, using Drizzle ORM and `drizzle-kit`, with one-click compatibility for:

* ✅ **Neon (serverless Postgres)**
* ✅ **Self-hosted Postgres (VPS)**
* ✅ **Docker-hosted Postgres**
* ✅ **Cloud Postgres (AWS RDS, Supabase, Railway, etc.)**

---

### 1. Default Setup: Neon (Production Ready)

A strong choice for most hosted scenarios:

#### `.env.production`

```env
DATABASE_URL=postgresql://user:pass@ep-XXXX.neon.tech/dbname?sslmode=require
```

#### Drizzle Connection

```ts
import { drizzle } from 'drizzle-orm/neon-http';
import { neon } from '@neondatabase/serverless';
import ws from 'ws';

neonConfig.webSocketConstructor = ws; // required for serverless environments
const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle({ client: sql });
```

#### Apply Schema

```bash
pnpm drizzle-kit push
# or
pnpm drizzle-kit generate && pnpm drizzle-kit migrate
```

This config uses the Neon serverless HTTP driver for low-latency, serverless & edge compatibility ([[neon.com](https://neon.com/docs/guides/drizzle?utm_source=chatgpt.com)][1], [[reddit.com](https://www.reddit.com/r/PostgreSQL/comments/1e562q1?utm_source=chatgpt.com)][2], [[orm.drizzle.team](https://orm.drizzle.team/learn/tutorials/drizzle-with-neon?utm_source=chatgpt.com)][3]).

---

### 2. Self-Hosted Postgres on VPS

Perfect for full control or compliance needs.

#### Install and Setup

```bash
sudo apt update && sudo apt install -y postgresql
sudo -u postgres psql -c "CREATE USER produser WITH ENCRYPTED PASSWORD 'prodpass'; CREATE DATABASE proddb OWNER produser;"
```

#### Configure Remote Access

* Edit `listen_addresses='*'` in `postgresql.conf`
* Add `host all all 0.0.0.0/0 md5` in `pg_hba.conf`
* Restart Postgres.

#### `.env.production`

```env
DATABASE_URL=postgresql://produser:prodpass@VPS_IP:5432/proddb
```

#### Drizzle Runtime

```ts
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool);
```

---

### 3. Docker-Hosted Postgres

Great for containerized production.

#### `docker-compose.prod.yml`

```yaml
version: '3.8'
services:
  db:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: proddb
      POSTGRES_USER: produser
      POSTGRES_PASSWORD: prodpass
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend

  app:
    build: .
    env_file: .env.production
    depends_on:
      - db
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
```

#### Deploy

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

#### `.env.production`

```env
DATABASE_URL=postgresql://produser:prodpass@db:5432/proddb
```

Run migrations before container startup ([[github.com](https://github.com/neondatabase/cloudflare-drizzle-neon?utm_source=chatgpt.com)][4]).

---

### 4. Cloud Postgres: RDS, Supabase, Railway

Managed Postgres with full uptime guarantees.

#### Setup

1. Provision instance, allow access from your app server.
2. Copy endpoint.

#### `.env.production`

```env
DATABASE_URL=postgresql://produser:prodpass@your-rds-endpoint.amazonaws.com:5432/proddb?sslmode=require
```

Connect using the same Drizzle setup as VPS/Docker.

---

### 5. Troubleshooting Guide

| Symptom        | Potential Fix                      |
| -------------- | ---------------------------------- |
| `ECONNREFUSED` | DB offline or wrong host/port      |
| SSL errors     | Add `?sslmode=require`             |
| Auth failed    | Verify credentials and roles       |
| Docker db down | Check `docker-compose ps` and logs |

---

### 6. Summary Table

| Deployment           | Connection URL Example                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| Neon                 | `postgresql://...neon.tech/db?sslmode=require`                          |
| VPS                  | `postgresql://user:pass@VPS_IP:5432/db`                                 |
| Docker Container     | `postgresql://user:pass@db:5432/db`                                     |
| Cloud (RDS/Supabase) | `postgresql://user:pass@host.rds.amazonaws.com:5432/db?sslmode=require` |

---

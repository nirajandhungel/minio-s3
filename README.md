# 🪣 MinIO Local S3 Storage

> Local S3-compatible object storage for development — drop-in replacement for Cloudflare R2 in production.

---

## 📌 Table of Contents

- [Why This Exists](#-why-this-exists)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Access](#-access)
- [Create a Bucket](#-create-a-bucket)
- [Environment Variables](#-environment-variables)
- [Node.js S3 Client](#-nodejs-s3-client)
- [Container Management](#-container-management)
- [Data Persistence](#-data-persistence)
- [Migrating to Cloudflare R2](#-migrating-to-cloudflare-r2)
- [MinIO vs Cloudflare R2](#-minio-vs-cloudflare-r2)

---

## 🧠 Why This Exists

When building backend systems (like media upload services), we need object storage that is:

- **S3-compatible** — works with existing AWS SDKs without code changes
- **Local** — no internet dependency, no cloud costs during development
- **Production-transferable** — swap MinIO for Cloudflare R2 by changing env vars only

MinIO serves as the local development replacement for Cloudflare R2.

---

## ✨ Features

- S3-compatible API
- Runs locally via Docker (single command)
- Web UI dashboard included
- Fully compatible with `@aws-sdk/client-s3`
- Zero code changes required when switching to Cloudflare R2

---

## 🔧 Prerequisites

- [Docker](https://www.docker.com/) installed and running

---

## 🚀 Quick Start

```bash
docker run -d \
  -p 9000:9000 \
  -p 9001:9001 \
  --name minio \
  -v minio_data:/data \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  quay.io/minio/minio server /data --console-address ":9001"
```

---

## 🌐 Access

| Interface     | URL                      |
|---------------|--------------------------|
| Console / UI  | http://localhost:9001    |
| S3 API        | http://localhost:9000    |

**Default credentials**

| Key      | Value        |
|----------|--------------|
| Username | `minioadmin` |
| Password | `minioadmin` |

> ⚠️ Change these credentials in any non-local environment.

---

## 📁 Create a Bucket

1. Open [http://localhost:9001](http://localhost:9001)
2. Log in with the credentials above
3. Navigate to **Buckets → Create Bucket**
4. Enter the bucket name:

```
futsmandu-media-dev
```

---

## ⚙️ Environment Variables

Add these to your backend `.env` file. Variable names mirror Cloudflare R2 for easy production swapping.

```env
CF_ACCOUNT_ID=local
R2_ACCESS_KEY_ID=minioadmin
R2_SECRET_ACCESS_KEY=minioadmin
R2_BUCKET_NAME=futsmandu-media-dev
R2_CDN_BASE_URL=http://localhost:9000
```

---

## 🧪 Node.js S3 Client

Works with both MinIO (local) and Cloudflare R2 (production) — only the env vars change.

```ts
import { S3Client } from '@aws-sdk/client-s3'

export const s3 = new S3Client({
  region: 'auto',
  endpoint: process.env.R2_CDN_BASE_URL,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
  forcePathStyle: true, // required for MinIO and R2
})
```

---

## ▶️ Container Management

```bash
# Start
docker start minio

# Stop
docker stop minio

# Get Envs
docker inspect minio

# View logs
docker logs minio
```

---

## 🔁 Data Persistence

Data is stored in a named Docker volume and survives container restarts.

```bash
-v minio_data:/data
```

To fully wipe all stored data:

```bash
docker volume rm minio_data
```

---

## ☁️ Migrating to Cloudflare R2

When moving to production, no code changes are needed — only update your environment variables.

### 1. Create an R2 Bucket

1. Go to **Cloudflare Dashboard → R2**
2. Click **Create Bucket**
3. Name it (e.g. `futsmandu-media-prod`)
4. Note your **Account ID** from the R2 overview page

### 2. Generate an API Token

1. Go to **Cloudflare Dashboard → My Profile → API Tokens**
2. Create a token with **R2 Object Read & Write** permissions
3. Save the **Access Key ID** and **Secret Access Key**

### 3. Update Environment Variables

```env
CF_ACCOUNT_ID=your_cloudflare_account_id
R2_ACCESS_KEY_ID=your_r2_access_key_id
R2_SECRET_ACCESS_KEY=your_r2_secret_key
R2_BUCKET_NAME=futsmandu-media-prod
R2_CDN_BASE_URL=https://<CF_ACCOUNT_ID>.r2.cloudflarestorage.com
```

> `forcePathStyle: true` must remain set — it is required by both MinIO and Cloudflare R2.

---

## 📊 MinIO vs Cloudflare R2

| Feature            | MinIO (Local)         | Cloudflare R2 (Prod)       |
|--------------------|-----------------------|----------------------------|
| Cost               | Free                  | Free egress within CF      |
| Setup              | Docker (1 command)    | Cloudflare Dashboard       |
| S3 Compatible      | ✅                    | ✅                          |
| Internet Required  | ❌                    | ✅                          |
| Data Location      | Local volume          | Cloudflare edge network    |
| Web UI             | ✅ (port 9001)        | ✅ (Cloudflare Dashboard)  |
| Custom Domain      | ❌                    | ✅ (via CF Workers / CDN)  |
| Code Changes       | None                  | None (env vars only)       |

---

*Part of the `futsmandu` backend infrastructure.*

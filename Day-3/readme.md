# DAY 3 · FILE UPLOADS + BACKGROUND JOBS

# Introduction

Modern backend applications often need to:

- Upload images
- Upload PDFs
- Store files in cloud storage
- Process files in the background
- Send emails asynchronously
- Generate reports
- Run scheduled tasks

Doing all this directly inside an HTTP request can make applications slow and unreliable.

That's why developers use:

1. Multipart/Form-Data + Multer
2. Object Storage (MinIO / AWS S3)
3. Job Queues (BullMQ)
4. Cron Jobs

---

# PART 1: FILE UPLOADS

# What is a File Upload?

A file upload happens when a client sends:

- Image
- PDF
- Video
- Audio
- Spreadsheet

to a server.

Example:

User uploads:

profile.jpg

Browser → Server

Server stores file.

---

# Why File Uploads Are Different

Normal API Request:

```json
{
  "name": "Farhad"
}
```

This is text data.

Files are binary data.

Because of this, a different format is required.

---

# What is Multipart/Form-Data?

Multipart/Form-Data is a special HTTP content type used for sending files.

Content-Type:

```http
multipart/form-data
```

Instead of sending one block of data, the request is split into multiple parts.

Example:

Part 1:
username

Part 2:
profile image

Part 3:
bio

Everything is sent together.

---

# Why JSON Cannot Upload Files Easily

JSON is designed for text.

Example:

```json
{
  "name": "John"
}
```

Images and videos are binary.

Multipart/form-data solves this problem.

---

# Multer Middleware

## What is Multer?

Multer is an Express middleware used for handling multipart/form-data.

It:

- Parses uploaded files
- Saves files
- Validates uploads
- Makes files accessible in Express routes

---

## Installation

```bash
npm install multer
```

---

## Basic Setup

```javascript
const multer = require("multer");

const upload = multer({
  dest: "uploads/"
});
```

---

## Upload Single File

```javascript
app.post(
  "/upload",
  upload.single("image"),
  (req, res) => {
    res.send("Uploaded");
  }
);
```

Field name:

```html
<input name="image" />
```

---

## Access Uploaded File

```javascript
req.file
```

Contains:

```javascript
{
  filename,
  path,
  size,
  mimetype
}
```

---

## Multiple Files

```javascript
upload.array("images", 5)
```

Maximum 5 files.

Access:

```javascript
req.files
```

---

# File Type Validation

Never trust user uploads.

Someone may upload:

- Malware
- Executable files
- Wrong formats

---

## Example Validation

```javascript
const upload = multer({
  fileFilter(req, file, cb) {

    const allowed = [
      "image/jpeg",
      "image/png"
    ];

    if (allowed.includes(file.mimetype)) {
      cb(null, true);
    } else {
      cb(new Error("Invalid file"));
    }
  }
});
```

---

# Size Limits

Without limits:

User uploads:

10GB video

Server crashes.

---

## Example

```javascript
const upload = multer({
  limits: {
    fileSize: 5 * 1024 * 1024
  }
});
```

5 MB maximum.

---

# Best Practices

Always:

- Validate file type
- Validate file size
- Rename files safely
- Scan files if possible
- Store outside application server

---

# PART 2: S3-COMPATIBLE STORAGE

# What is Object Storage?

Object storage stores files as objects.

Examples:

- Images
- Videos
- PDFs
- Backups

---

# Why Not Store Files on Server?

Suppose:

Server A stores image.

Request later reaches:

Server B

Image missing.

Problem.

---

# Better Solution

Store files in centralized storage.

All servers can access it.

---

# AWS S3

S3 stands for:

Simple Storage Service

Provided by Amazon.

Very popular cloud storage.

---

# Common S3 Concepts

Bucket

Like a folder.

Example:

```text
user-images
```

Object

Actual file.

Example:

```text
avatar.png
```

Key

Unique file path.

Example:

```text
users/123/avatar.png
```

---

# MinIO

MinIO is an open-source S3-compatible storage server.

Runs locally.

Perfect for development.

---

# Why Use MinIO?

Development:

MinIO

Production:

AWS S3

Same API.

Minimal code changes.

---

# Install MinIO

Docker:

```bash
docker run \
-p 9000:9000 \
-p 9001:9001 \
minio/minio server /data
```

---

# AWS SDK Example

```javascript
const {
  S3Client
} = require("@aws-sdk/client-s3");
```

---

# Create Client

```javascript
const s3 = new S3Client({
  region: "us-east-1"
});
```

---

# Upload File

```javascript
await s3.send(
  new PutObjectCommand({
    Bucket: "images",
    Key: "avatar.png",
    Body: fileBuffer
  })
);
```

---

# Download File

```javascript
await s3.send(
  new GetObjectCommand({
    Bucket: "images",
    Key: "avatar.png"
  })
);
```

---

# Benefits of S3 Storage

- Scalable
- Reliable
- Cheap
- Shared across servers
- Backup friendly

---

# PART 3: BULLMQ JOB QUEUES

# What is a Job Queue?

A job queue stores tasks to be executed later.

Instead of:

Client waits

Server processes immediately

We can:

1. Accept request
2. Queue task
3. Process later

---

# Real Examples

Send email

Generate PDF

Resize image

Export CSV

Process video

---

# Why Use Queues?

Without Queue:

User waits 30 seconds.

Bad experience.

With Queue:

Request finishes instantly.

Worker handles heavy task later.

---

# BullMQ

BullMQ is a Redis-based queue system.

Built for Node.js.

---

# Components

Queue

Stores jobs.

Worker

Processes jobs.

Redis

Stores queue data.

---

# Installation

```bash
npm install bullmq
```

---

# Create Queue

```javascript
const { Queue } =
require("bullmq");

const emailQueue =
new Queue("emails");
```

---

# Add Job

```javascript
await emailQueue.add(
  "welcome-email",
  {
    userId: 1
  }
);
```

---

# Worker

```javascript
const { Worker } =
require("bullmq");

new Worker(
  "emails",
  async (job) => {

    console.log(job.data);

  }
);
```

---

# Job Data

```javascript
job.data
```

Contains payload.

Example:

```javascript
{
  userId: 1
}
```

---

# Retry Logic

Workers fail sometimes.

Examples:

- Email service down
- API timeout
- Database unavailable

---

## Retry Example

```javascript
queue.add(
  "email",
  data,
  {
    attempts: 5
  }
);
```

BullMQ retries automatically.

---

# Exponential Backoff

Instead of retrying instantly:

Retry schedule:

1 sec

2 sec

4 sec

8 sec

---

Example:

```javascript
{
  attempts: 5,
  backoff: {
    type: "exponential",
    delay: 1000
  }
}
```

---

# Dead Letter Queue (DLQ)

What if retries still fail?

Job should not disappear.

Move it to:

Dead Letter Queue

---

## Purpose

Store permanently failed jobs.

Allows:

- Investigation
- Manual retries
- Debugging

---

## Example Flow

Job created

↓

Worker fails

↓

Retry 5 times

↓

Still fails

↓

Move to DLQ

---

# PART 4: CRON JOBS

# What is a Cron Job?

Cron job = task that runs automatically on a schedule.

Examples:

- Send daily emails
- Clean logs
- Generate reports
- Backup database

---

# Cron Schedule Examples

Every minute:

```text
* * * * *
```

Every hour:

```text
0 * * * *
```

Midnight daily:

```text
0 0 * * *
```

---

# Node Cron

Installation:

```bash
npm install node-cron
```

---

# Example

```javascript
const cron =
require("node-cron");

cron.schedule(
  "* * * * *",
  () => {
    console.log("Runs every minute");
  }
);
```

---

# Multi-Process Problem

Suppose:

4 server instances.

Cron job exists on all servers.

Result:

Job runs 4 times.

Bad.

---

# Example Problem

Send daily email.

4 servers running.

Every user receives:

4 emails.

---

# Preventing Duplicate Execution

Need a distributed lock.

Only one server gets lock.

Only that server runs job.

---

# Redis Lock Concept

Server A:

Lock acquired.

Runs task.

Server B:

Lock denied.

Skips task.

---

# Common Solutions

- Redis locks
- Database locks
- BullMQ repeatable jobs
- Leader election

---

# Production Recommendation

For scheduled background tasks:

Cron
↓
Creates Job
↓
BullMQ Queue
↓
Worker Processes Job

This is more reliable than running heavy work directly inside cron.

---

# Example Architecture

User Uploads Image

↓

API Server

↓

Store File in S3

↓

Create Queue Job

↓

Worker Resizes Image

↓

Save Processed Image

---

# Real-World Backend Flow

User uploads image

↓

Multer validates

↓

File uploaded to S3

↓

BullMQ job created

↓

Worker processes image

↓

Database updated

↓

User notified

---

# Best Practices Summary

File Uploads

- Validate MIME type
- Limit file size
- Use multer
- Never trust client data

Storage

- Use S3-compatible storage
- MinIO locally
- AWS S3 in production

BullMQ

- Queue heavy work
- Use retries
- Use backoff
- Monitor failed jobs

Cron Jobs

- Use scheduling carefully
- Prevent duplicate execution
- Use distributed locks
- Prefer queue-based processing

---

# Quick Revision

Multipart/Form-Data
- HTTP format for file uploads

Multer
- Express middleware for uploads

File Validation
- Restrict file type and size

S3
- Cloud object storage

MinIO
- Local S3-compatible storage

BullMQ
- Redis-based job queue

Worker
- Executes queued jobs

Retry Logic
- Automatic reprocessing after failure

Dead Letter Queue
- Stores permanently failed jobs

Cron Job
- Runs tasks on schedules

Distributed Lock
- Prevents duplicate execution across servers

These concepts are the foundation of scalable backend systems used in social media platforms, e-commerce applications, SaaS products, file-sharing systems, and enterprise applications.

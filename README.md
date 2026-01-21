# Next.js S3 File Uploader

A web application built with **Next.js** that allows users to upload files directly to an **AWS S3 bucket** using the **AWS SDK**.  
This project demonstrates secure file uploads, server-side handling, and cloud storage integration.

---

## 🚀 Features

- Upload files from a web interface
- Store files securely in AWS S3
- Uses AWS SDK for S3 operations
- Server-side upload handling with Next.js
- Clean and minimal UI
- Ready to extend (file listing, delete, permissions)

---

## 🛠 Tech Stack

- **Frontend:** Next.js (React)
- **Backend:** Next.js API Routes
- **Cloud Storage:** AWS S3
- **SDK:** AWS SDK for JavaScript
- **Language:** JavaScript / TypeScript

---

## ⚙️ Prerequisites

Before running the project, make sure you have:

- Node.js (v18+ recommended)
- An AWS account
- An S3 bucket created
- AWS Access Key & Secret Key

---

## 🔐 Environment Variables

Create a `.env.local` file in the root directory:

```env
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=your_region
AWS_S3_BUCKET_NAME=your_bucket_name

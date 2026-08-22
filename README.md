# cloud-media-proxy-engine
Server-less video processing pipeline for editors.
# Cloud Asset Engine for Editors

A serverless, event-driven cloud pipeline that automatically generates lightweight editing proxies and extracts color metadata when heavy media files are uploaded.

## 🚀 Architecture Flow
[ Editor Upload ] ➔ [ Amazon S3 ] ➔ [ AWS Lambda + FFmpeg ] ➔ [ Processed Proxy ]

## 💡 Why I Built This
As a creator and developer, I wanted to eliminate slow local render times by moving heavy video transcoding tasks entirely to the cloud using serverless microservices.

## 🛠️ Tech Stack
- **Compute:** AWS Lambda (Python)
- **Storage:** Amazon S3
- **Media Processing:** FFmpeg
- **Infrastructure:** Event-driven cloud triggers

# AWS S3 and EC2 Setup

This project demonstrates how to create an Amazon S3 bucket, launch an Amazon EC2 instance, configure IAM permissions, and connect EC2 with S3 using the AWS CLI.

---

## Architecture

```text
                    AWS CLOUD
┌───────────────────────────────────────────┐
│                                           │
│             ┌──────────────┐              │
│             │     EC2      │              │
│             │ Amazon Linux │              │
│             └───────┬──────┘              │
│                     │                     │
│                  IAM Role                 │
│                     │                     │
│                     ▼                     │
│             ┌──────────────┐              │
│             │      S3      │              │
│             │    Bucket    │              │
│             └──────────────┘              │
│                                           │
└───────────────────────────────────────────┘
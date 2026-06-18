---
layout: default
title: "Privacy Policy"
---

# Privacy Policy

**Last updated: June 19, 2026**

## 1. Introduction

This privacy policy describes how Jamie Bot ("Jamie", "we", "the bot") collects, uses, and protects your data when you interact with it on Discord.

## 2. Data We Collect

### 2.1 Data You Provide
- **Messages**: Text messages sent to or mentioning Jamie in Discord servers or DMs
- **Attachments**: Files, images, and voice messages sent to Jamie
- **Commands**: Bot commands and parameters you use

### 2.2 Data Collected Automatically
- **Discord User ID**: Your unique Discord identifier
- **Username and Display Name**: Your Discord username
- **Server Context**: The server and channel where interactions occur
- **Timestamps**: When messages are sent

### 2.3 Data We Do NOT Collect
- We do not collect messages that are not directed at or mentioning Jamie
- We do not collect your email address, IP address, or device information
- We do not collect data from other Discord bots

## 3. How We Use Your Data

- **Responding to you**: Processing your messages to generate helpful responses
- **Voice transcription**: Converting voice messages to text using Groq Whisper API (audio is not stored after transcription)
- **Session memory**: Maintaining conversation context within a session for coherent interactions
- **Workspace memory**: Storing notes and preferences in local files to improve future interactions (limited to the bot operator's workspace)

## 4. Data Storage

- **Session data**: Stored temporarily in memory during active sessions
- **Workspace files**: Stored locally on the bot's server (LXC container)
- **No cloud storage**: Your message data is not uploaded to external databases or cloud storage beyond the AI processing APIs

## 5. Third-Party Data Sharing

Your messages are sent to the following services for processing:
- **Anthropic (Claude)**: For AI language processing and response generation
- **Groq**: For voice message transcription only

These services have their own privacy policies:
- Anthropic: https://www.anthropic.com/privacy
- Groq: https://groq.com/privacy-policy/

We do not sell, rent, or share your data with any other third parties.

## 6. Data Retention

- **Messages**: Not permanently stored. Session context is cleared when sessions end.
- **Voice messages**: Processed in real-time and not retained after transcription.
- **Memory files**: Operator-facing notes may persist on the local server but do not contain raw message logs.

## 7. Your Rights

You have the right to:
- **Ask what data we have**: Request information about data associated with your Discord ID
- **Request deletion**: Ask us to delete any stored data related to you
- **Opt out**: Stop interacting with Jamie at any time

To exercise these rights, contact the bot operator via Discord.

## 8. Children's Privacy

Jamie is not intended for use by individuals under the age of 13. We do not knowingly collect data from children under 13.

## 9. Security

We take reasonable measures to protect your data, including:
- Running on a private server with restricted access
- Not storing sensitive data in plain text
- Using encrypted connections (HTTPS/TLS) for all API communications

## 10. Changes to This Policy

We may update this privacy policy at any time. Changes will be noted by updating the "Last updated" date.

## 11. Contact

For privacy concerns or data requests, contact the bot operator via Discord.

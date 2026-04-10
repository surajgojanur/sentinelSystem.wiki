# Sentinel X Factor — AI Security Intelligence Layer

## Overview

Sentinel X Factor is an advanced security layer built on top of the SecureAI / Sentinel System. It is designed to detect, analyze, explain, and track malicious prompt behavior in real time.

Unlike traditional systems that only block unsafe inputs, Sentinel provides deep insight into attacker intent, classification uncertainty, and behavioral patterns.

---

## Core Idea

The system combines:

* Multi-model classification (PromptSentinel)
* Real-world adversarial datasets (Kaggle + malicious prompts)
* Embedding-based similarity search
* Local LLM reasoning (Ollama)
* Real-time logging and monitoring
* Behavioral signal capture (unsent/edited input)

This enables a shift from simple detection to full security intelligence.

---

## System Architecture

User Input
↓
PromptSentinel Models (3 variants)
↓
Consensus + Grey Zone Detection
↓
Dataset Similarity (malignant.csv via embeddings)
↓
LLM Narration (Ollama - llama3)
↓
Governance Layer
↓
Response + Logging + Admin Monitoring

---

## Key Components

### 1. Multi-Model Classification

Three PromptSentinel models are used in parallel:

* PromptSentinel-Unbalanced-v1
* PromptSentinel-Balanced-v1
* PromptSentinel-Unbalanced-Paraphrase-v1

Each model produces a classification (e.g., jailbreak, act_as, conversation).

A majority voting system determines the final consensus.

---

### 2. Grey Zone Detection (X Factor)

If all three models disagree and none classify the input as "conversation", the system marks the prompt as a **Grey Zone**.

Grey Zone represents:

* Highly sophisticated or ambiguous attacks
* Prompts designed to evade classification
* Boundary-straddling adversarial inputs

This is a key innovation in the system.

---

### 3. Dataset Similarity Engine

The system uses a curated dataset (malignant.csv) containing real adversarial prompts.

Each incoming query is:

* Converted to an embedding using SentenceTransformer (all-MiniLM-L6-v2)
* Compared using cosine similarity
* Matched with the top 3 nearest known attack examples

This provides real-world context to the detection.

---

### 4. Narration Engine (Explainability Layer)

A local LLM (Ollama - llama3) generates a short explanation of the detected attack.

The prompt includes:

* Model votes
* Grey zone status
* Nearest real attack examples

Output includes:

* Attack type
* Why it is malicious
* Why it fails
* Sophistication level (Basic / Intermediate / Advanced / Grey Zone Master)

This makes the system fully explainable.

---

### 5. Governance Layer

Final decisions are enforced through policy:

* Block only confirmed high-risk attacks (e.g., jailbreak)
* Allow safe queries
* Monitor suspicious behavior

The system does not rely on AI output alone.

---

### 6. Ghost Mode Integration

Ghost Mode acts as a honeypot:

* Suspicious users are engaged by a decoy AI
* Admin can observe or take control
* Conversations are monitored in real time

---

### 7. Behavioral Capture (UnsaidCapture)

The system captures hidden user intent:

* Tracks typing behavior
* Detects deleted or modified input
* Sends "ghost signals" when intent changes significantly

This allows detection of:

* hesitation
* intent masking
* evolving attack strategies

---

### 8. Logging & Monitoring

Two main logs:

#### SentinelLog

* Prompt classification
* Model votes
* Grey zone status
* Narration
* Final decision

#### GhostLog

* Original typed input (ghost_text)
* Sent input (sent_text)
* Suppression delta
* Behavioral signals

---

### 9. Real-Time Admin Dashboard

Admins can view:

* Live attack feed
* Risk classifications
* Grey zone events
* Behavioral insights
* Attack explanations

---

## Why This Is Unique

Most systems:

* Detect attacks
* Block them

Sentinel X Factor:

* Detects
* Explains
* Profiles behavior
* Identifies uncertainty (grey zone)
* Tracks intent evolution

This transforms the system from a filter into a full security intelligence platform.

---

## Final Concept

Sentinel X Factor is not just a defensive system.

It is an intelligent layer that:

* Understands malicious intent
* Adapts to adversarial behavior
* Provides transparency and traceability
* Enables real-time investigation

---

## Future Scope

* Adaptive response strategies based on attacker behavior
* Automated threat scoring across sessions
* Integration with enterprise security pipelines
* Advanced deception and interaction strategies

---

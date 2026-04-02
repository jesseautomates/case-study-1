# Case Study 1: AI-Powered Support RCA & Action Engine

An AI-powered Root Cause Analysis (RCA) system built with **n8n** and **OpenAI** that transforms support ticket data into **automated actions, operational workflows, and leadership intelligence**.

---

## Overview

Support teams don’t just need to resolve tickets — they need to understand:

- Why issues are happening  
- What actions should be taken  
- How to prevent repeat problems  

In most organizations:
- RCA is manual or inconsistent  
- Insights are disconnected from execution  
- Trends are identified too late  
- Leadership lacks clear, actionable reporting  

This case study demonstrates how to build an **end-to-end AI-powered RCA system** that:

- Classifies and enriches ticket data  
- Identifies root causes  
- Prioritizes actions  
- Routes work to the correct teams  
- Generates leadership-level insights  

The result is a system that transforms support from **reactive → proactive**.

---

## Architecture

This system is built as a **layered operating model**:

1. **AI Processing & Orchestration**
2. **Decision & Prioritization**
3. **Execution & Action**
4. **Leadership Intelligence Output**

![Architecture](process-flow.png)

---

## Problem

Support organizations struggle to operationalize RCA:

- High volume of tickets makes manual analysis difficult  
- Root causes are identified but not acted on  
- No consistent prioritization framework  
- Work is not routed efficiently to the right teams  
- Leadership lacks visibility into trends and risks  

---

## Solution

This workflow introduces an **AI-powered RCA & Action Engine** that:

- Uses AI to classify and extract root causes  
- Applies prioritization logic based on impact and trends  
- Routes work into structured operational paths  
- Generates automated outputs for both execution and reporting  

---

## What This Workflow Does

- Classifies tickets using AI  
- Extracts and structures root cause data  
- Separates known vs unknown issues  
- Prioritizes actions based on frequency, impact, and trends  
- Routes work to:
  - Engineering  
  - Knowledge Base  
  - Automation  
  - Monitoring  
- Generates structured outputs for downstream systems  
- Produces leadership-ready insights  

---

## How It Works

### 1. Data Ingestion

- Source: Excel dataset  
- File: `Case Study 1 Data - RCA Engine.xlsx`  
- Contains mixed ticket data (signal + noise)

---

### 2. AI Classification & Enrichment

- Categorizes issues  
- Extracts root causes  
- Formats structured outputs  

---

### 3. Root Cause Confidence Layer

- Known → Auto-classified  
- Unknown → Flagged for review  

---

### 4. Decision & Prioritization

- Groups issues into categories:
  - Engineering Issues  
  - Knowledge Gaps  
  - Automation Opportunities  
  - Monitor / No Action  

- Applies prioritization logic:
  - Frequency  
  - Impact  
  - Trend signals  

---

### 5. Action Routing

Automatically routes work based on RCA:

- Engineering → Task creation  
- Knowledge → Documentation updates  
- Automation → Opportunity identification  
- Monitoring → Alerting  

---

### 6. Operational Outputs

Example payloads generated:

- Engineering task  
- Knowledge base update  
- Automation opportunity  
- Monitoring alert  

---

### 7. Leadership Intelligence

Aggregates outputs into:

- Root cause distribution  
- Actionable workstreams  
- Emerging trends  
- Strategic recommendations  

---

## Example Outputs

### Architecture
![Process Flow](architecture-flow.png)

---

### Leadership Summary Email
![Leadership Email](leadership-summary-email-example.png)

---

### Monitoring Alert Example
![Monitoring Alert](monitor-email-example.png)

---

### Engineering Payload Example
![Engineering Payload](sample-engineering-payload.png)

---

### Knowledge Payload Example
![Knowledge Payload](sample-knowledge-payload.png)

---

## Workflow File

- n8n workflow export:  
  `Case Study 1_RCA Engine w_ tasks and reporting.json`

---

## Data File

- Sample dataset:  
  `Case Study 1 Data - RCA Engine.xlsx`

---

## Key Outcomes

- ↓ 50% reduction in manual triage effort *(simulated)*  
- Structured routing of RCA-driven work  
- Faster identification of systemic issues  
- Clear alignment between support, engineering, and operations  
- Scalable to 10,000+ tickets per week  

---

## Why This Matters

Most teams stop at identifying problems.

This system demonstrates how to:

> **Turn root cause insights into real operational action.**

---

## Tech Stack

- **n8n** (workflow orchestration)  
- **OpenAI API** (classification + reasoning)  
- **Excel / structured dataset** (input data)  
- Email integrations (alerting + reporting)  

---

## Case Study Series

This project is part of a broader portfolio focused on **AI + Support Operations + Automation**.

Future case studies will simulate real-world scenarios such as:

- Self-service deflection systems  
- Customer health and risk detection  
- AI agent assist workflows  
- End-to-end support intelligence systems  

---

## Additional Documentation

- Detailed breakdown:  
  `Case Study 1 Information.docx`

---

## Author

Built by Jesse Snow  
Focused on **Support Operations, AI Automation, and Scalable Systems Design**

---

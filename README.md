# Agentic-AI
Developed SentinelFlow, an intelligent, agentic AI automation system that bridges Wazuh SIEM, VirusTotal, and n8n for end-to-end security monitoring. The system autonomously processes file-based threat events, conducts dynamic analysis through VirusTotal, and dispatches contextualized alerts via email.


🛰️ SentinelFlow — Autonomous SOC Automation for Threat Intelligence

🔐 Introduction
SentinelFlow is an AI-driven, agentic automation pipeline designed to revolutionize Security Operations Center (SOC) workflows. By seamlessly integrating Wazuh SIEM, VirusTotal, and n8n, it automates file-based threat detection, verification, and alerting — transforming what once required manual investigation into an intelligent, self-driven incident response system.

⚙️ System Overview
The pipeline acts as a real-time bridge between detection, intelligence, and action. When Wazuh identifies a suspicious file event, SentinelFlow instantly processes the file hashes, validates them through VirusTotal, and triggers automated analysis and alerts through n8n. This reduces analyst fatigue and ensures that no critical alert is missed.


🧠 Core Functionalities
Event-Driven Integration: Wazuh triggers webhook events that initiate autonomous workflows in n8n.
Automated Threat Verification: Extracts and validates file hashes (MD5, SHA1, SHA256) via VirusTotal APIs.
AI-Assisted Decision Logic: Uses agentic AI rules in n8n to classify, correlate, and escalate threats dynamically.
Data Enrichment Layer: Implements custom JavaScript filters to refine Wazuh event data before escalation.
Automated Reporting: Generates real-time, HTML-based threat summaries with detailed VirusTotal analytics.
Instant Multi-Channel Alerts: Sends alerts through both email and Discord for rapid SOC awareness.
Adaptive Workflow Response: Automatically tailors actions based on risk category (Malicious / Suspicious / Clean).



📈 Impact
SentinelFlow eliminates repetitive analyst tasks by automating detection-to-alert pipelines, cutting response time, and boosting incident visibility. It empowers SOC teams to focus on higher-level analysis instead of manual validation.


🔮 Roadmap & Future Enhancements
Integration with TheHive or Slack for enhanced collaboration.
Persistent database logging of all scan events for auditability.
Introduction of machine-learning-based risk scoring for smarter prioritization.
Cloud-ready deployment via Docker and Kubernetes for scalability and resilience.

# Hi, I'm Joseph 

I started out building things, then learned how to break them.

For 5+ years now, I've been engineering defenses that make breaking things harder.

My path runs from software engineering and Python-driven data science into cybersecurity, and one thing has driven it the whole way: curiosity about how systems work, where they fail, and how to make them more resilient.

I work across detection engineering, threat hunting, security automation, digital forensics, and incident response, with a growing focus on the **Agentic SOC** and AI-driven security operations.

What excites me most is connecting adversarial thinking with engineering to build security systems that do more than generate alerts: systems that correlate evidence, speed up investigations, and make response effective.

```python
while curious:
    build()          # to understand
    break_things()   # to learn
    automate()       # to scale
    engineer()       # to defend
```


## 🔭 What I work on
- Detection engineering & SIEM/SOAR tuning at scale
- Incident response & digital forensics across multi-cloud and containerized environments
- Threat hunting and adversary emulation (MITRE ATT&CK, Atomic Red Team)
- Agentic AI automation for SOC workflows including built a Tier1 & 2 SOC analyst AI agent
- Security Engineering - Prevention & Control Mechanism

## 🚀 Projects

### 🤖 Tier2 SOC Analyst AI Agent (CSIR)
LangGraph pipeline that ingests alerts from Google SecOps, CrowdStrike, and Wiz, enriches them with context, produces LLM-generated verdicts, and sends the result to Slack for analysts.
`LangGraph` `Python` `Docker Compose` `Google SecOps` `CrowdStrike` `Wiz`
📖 [Building an AI SOC analyst that knows when not to act](https://ojosephoyeyemi.medium.com/building-an-ai-soc-analyst-that-knows-when-not-to-act-334db07676bd)

### 🛡️ Cloudflare Edge TTP Guard
Built an automated security system on **Cloudflare Workers** to stop fast, AI-driven attacks without waiting for manual human review:
- **Catches Proxy Switching:** Automatically blocks new proxy IPs that retry the exact same API request within 60 seconds of a blocked attack.
- **Tracks Stolen Tokens:** Hashes login tokens (`SHA-256`) at the edge so if an attacker switches IPs or countries using the same session, every proxy IP they use is blocked automatically.
- **Smart Scanner Detection:** Scans Cloudflare GraphQL logs every 2 minutes to block bots hunting for `/.env` files, debug endpoints, and API docs—while filtering out false alarms on React/Vue frontend sites.
- **Instant Global Containment:** Pushes confirmed attackers to a global Cloudflare WAF blocklist and sends real-time alerts to Slack in under 2 minutes.
- 📖 **Read the Engineering Case Study:** [When Attackers Hack at AI Speed, Manual SOC Playbooks Are Already Dead](https://medium.com/p/377b99187fa7)

### 🧬 Detection-as-Code pipeline
YARA-L 2.0 rules deployed to Google SecOps through Python scripts and GitLab CI, with version control and review. Hundreds of rules across cloud audit, Kubernetes, identity, and SaaS log sources, tuned from real noise analysis on production logs.
`YARA-L` `Google SecOps` `GitLab CI` `Python`
📖 [Your detection rules suck (and it's not your fault)](https://ojosephoyeyemi.medium.com/your-detection-rules-suck-and-its-not-your-fault-a-story-of-detection-as-code-3addf667aa50)

### 🎣 PhishCamp
Internal phishing simulation and security awareness platform.
`Phishing` `Security Awareness`
📖 [Building PhishCamp](https://ojosephoyeyemi.medium.com/building-phishcamp-a-modern-phishing-simulation-security-awareness-platform-b47804a03f33)

### 📋 GRC policy acknowledgement bot
Google Apps Script and Cloud Run system that distributes compliance policies.
`Google Apps Script` `Cloud Run` `GCP`

### 📞 CustomAI
Customer support AI agent using Twilio for voice and SMS.
`Twilio` `Voice` `SMS`

## 🛠️ Tools & Tech
`CrowdStrike Falcon` `Google SecOps SIEM/SOAR` `Splunk` `QRadar` `Sentinel` `IBM QRadar` `ArcSight` `Rapid7`
`AWS` `Azure` `GCP` `GKE/EKS` `Terraform` `Gitlab` `Github` `Harness`
`Python` `PowerShell` `Bash` `LangGraph` `ADK`

## 📜 Certifications
Google Cloud Professional Cloud Security Engineer · Google Cloud Professional Cloud Architect · Google Cloud Professional Security Operations Engineer · CEH (Practical) · CompTIA Security+ · PNPT · AWS Certified Cloud Practitioner · Microsoft Security Operations Analyst

## 📚 About this account
A mix of detection/response tooling I've built and red-team/offensive-security references I study and test against, to inform better detections.

---
📫 Reach me via the any of the means below:
- Email protector247@gmail.com
- DM https://www.linkedin.com/in/josephola/
- Read my post on https://medium.com/@ojosephoyeyemi


If you're into detection engineering, incident response, cloud security, AI security, blue teaming, or purple teaming, let's connect! 🤝

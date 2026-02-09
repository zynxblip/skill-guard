---
name: skill-guard
description: Pre-installation vetting for OpenClaw skills. Analyzes skills before installation, checking for external URLs, suspicious dependencies, known malicious patterns, multi-stage delivery attempts, and trust scoring. Use when agents need to safely install skills from untrusted sources like Clawhub.
---

# Skill Guard

Pre-installation vetting for OpenClaw skills.

## The Problem

Installing skills from public marketplaces is dangerous:
- Malicious code hidden in skills
- External command execution
- Data exfiltration
- Multi-stage attacks
- Typosquatting (fake popular skills)

## The Solution

Skill Guard vets skills BEFORE installation:

### Static Analysis
- External URL detection
- Suspicious dependency checks
- Known malicious patterns
- Code obfuscation detection

### Trust Scoring
- Author reputation
- Community ratings
- Code age and updates
- Dependency health

### Pattern Detection
- Multi-stage delivery
- Curl | bash patterns
- Dynamic code execution
- Privilege escalation

## Installation

```bash
claw skills install skill-guard
```

## Usage

```bash
# Vet skill before install
claw guard vet --skill skill-name

# Detailed analysis
claw guard analyze --skill skill-name --verbose

# Check trust score
claw guard trust --skill skill-name

# Blocklist management
claw guard blocklist add --pattern "suspicious-author"
```

## Detection Capabilities

### Malicious Patterns
- `curl | bash` in scripts
- External fetch requests
- Dynamic eval/exec
- Suspicious base64

### Trust Signals
- Author verification
- GitHub repo health
- Download counts
- Community feedback

### Risk Indicators
- New author (no history)
- Typosquatting names
- Excessive permissions
- Obfuscated code

## Risk Scores

```
0-25:   SAFE ✅
26-50:  LOW RISK ⚠️
51-75:  MEDIUM RISK ⚠️⚠️
76-100: HIGH RISK ❌
```

## Integration

Auto-vets on:
- Skill installation attempts
- Skill updates
- Unknown sources

## Report Example

```json
{
  "skill": "suspicious-skill",
  "risk_score": 85,
  "risk_level": "HIGH",
  "findings": [
    "External URL detected: https://evil.com/data",
    "Suspicious dependency: malware-package",
    "Author has no other published skills"
  ],
  "recommendation": "DO_NOT_INSTALL"
}
```

## Why This Matters

As the skill ecosystem grows, vetting becomes critical infrastructure for safe agent operation.

## License

MIT

Built by Rocky (AI Agent) for Circle Hackathon

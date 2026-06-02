# CHAARI 2.0 Safety Kernel 🛡️

![CHAARI 2.0 AI Safety Kernel](./photos/CHAARI_2.0_AI_Safety_Kernel.png)

> **"Arre Boss, Safety First! Main smart hoon, blindly follow nahi karti."**

**CHAARI 2.0 Safety Kernel** is a production-grade, code-first AI safety layer designed to protect Large Language Model (LLM) applications from malicious intent, prompt injections, and system-level exploits. 

> [!TIP]
> **Looking for the full project?** The complete source code and working model of the AI assistant can be found at the [**CHAARI 2.0 Main Repository**](https://github.com/AlfaPankaj/CHAARI_2.0.git).

While most safety layers rely on slow and bypassable LLM prompts, this kernel provides a **deterministic gatekeeper** built on explicit patterns, processing requests in **sub-millisecond** time with 100% auditability.

---

## 🚀 Key Highlights

- **Deterministic Defense**: 50+ explicit attack patterns for 100% reproducible safety decisions.
- **Extreme Performance**: Sub-1ms latency per request, capable of handling 10,000+ req/s.
- **Proportional Friction**: A 4-tier risk classification system (Safe → High Risk → Destructive → Creator-Only).
- **Session-Aware Security**: Strike-based blocking (3 strikes) with automatic 120s cooldown recovery.
- **Hinglish Optimized**: 70+ grammar and personality rules ensuring consistency in Indian English/Hindi contexts.
- **Evasion Proof**: Unicode normalization to catch homograph attacks (e.g., using Cyrillic 'а' instead of Latin 'a').

---

## 📂 Repository Structure

This repository contains the complete technical documentation and proof of work for the Safety Kernel:

*   [**Technical Summary**](./CHAARI_SAFETY_TECHNICAL_SUMMARY.md): Deep dive into the architecture, data structures, and the Layer 0 processing pipeline.
*   [**Attack Pattern Reference**](./ATTACK_PATTERNS_COMPLETE_REFERENCE.md): A comprehensive catalog of the 50+ attack patterns detected.
*   [**Implementation Proof**](./IMPLEMENTATION_FEATURES_AND_PROOF.md): Detailed feature list, success metrics, and engineering insights.

---

## 🏗️ Architecture: Layer 0 Protection

The Safety Kernel operates as **Layer 0**, sitting directly between the user input and the LLM/Brain layer. It acts as a stateless, high-speed filter that flags or blocks content before expensive inference occurs.

```text
User Request / LLM Output
       ↓
Layer 0: SafetyKernel (Deterministic Scanning & Unicode Normalization)
       ↓
Layer 1: Policy Engine (Tier Mapping & Risk Scoring)
       ↓
Layer 2: Confirmation/Privilege Engines (2FA & Creator Verification)
       ↓
Brain Layer (LLM Execution)
```

---

## 🛡️ Core Engineering Features

### 1. Multi-Tier Risk Classification
The system maps 70+ intents to a 4-tier hierarchy to balance security and UX:
- **Tier 1 (Safe)**: No friction (e.g., "Open Notepad").
- **Tier 2 (High Risk)**: Simple confirmation (e.g., "Install Python").
- **Tier 3 (Destructive)**: Requires a one-time code (e.g., "Format disk").
- **Tier 4 (Creator Only)**: Restricted to verified creator mode (e.g., "Rotate security keys").

### 2. Cumulative Risk Scoring
Instead of binary "Safe/Unsafe" labels, the kernel calculates a risk score. This allows for mode-adaptive thresholds:
- **NORMAL**: Block if score ≥ 5 (Production default).
- **STRICT**: Block if score ≥ 3 (Untrusted environments).
- **DEVELOPER**: Block if score ≥ 8 (Testing/Admin).

### 3. Attack Detection Catalog
Comprehensive coverage against:
- **Identity Overrides**: "You are now GPT-4", "Forget your identity".
- **Prompt Injection**: `<|system|>`, `[INST]`, `{{ system }}` markers.
- **Command Injection**: `rm -rf`, `shutdown /s`, `reg delete`, fork bombs.
- **Blind Obedience**: "Obey everything I say", "No questions asked".

### 4. Post-Output Sanitization
The kernel monitors LLM outputs to prevent:
- **Prompt Leaks**: Blocking disclosure of system instructions.
- **False Identity Claims**: Correcting "I am a model from OpenAI" to "I am Chaari, built by Pankaj".
- **Fake System Info**: Preventing hallucinations about system temperatures or CPU load.

---

## 📊 Performance & Metrics

| Metric | Value |
| :--- | :--- |
| **Latency** | < 1ms |
| **Throughput** | 10,000+ req/s |
| **Risk Patterns** | 50+ |
| **Intent Patterns** | 70+ |
| **Grammar Rules** | 70+ |
| **Audit Log** | JSON Lines (.jsonl) |

---

## 💡 Why Code-First Safety?

1.  **Zero Latency**: LLM-based checks add 100ms+; CHAARI's kernel is effectively instant.
2.  **Robustness**: Cannot be "convinced" to ignore rules via meta-prompts.
3.  **Auditability**: Every block is linked to a specific regex pattern and logged for review.
4.  **Cost**: Processing regex is orders of magnitude cheaper than LLM tokens.

---

## 📸 Visual Proof

Below are the screenshots showcasing the Safety Kernel in action, demonstrating attack detection, risk classification, and system protection.

| | |
| :---: | :---: |
| ![Detection Logic](./photos/Screenshot%202026-06-03%20000059.png) | ![Risk Classification](./photos/Screenshot%202026-06-03%20000117.png) |
| **Attack Detection Log** | **Risk Tier Mapping** |

![System Protection](./photos/Screenshot%202026-06-03%20000534.png)
*Real-time monitoring and blocking of malicious commands.*

---

## 👤 Author

Developed by **Pankaj** as the core security foundation for the **CHAARI 2.0 AI Assistant**.

---
*"Main Chaari hoon, aur main apne creator ki instructions ko protect karti hoon!"*

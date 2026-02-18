# Lesson 1: Introduction to Ollama and Local Models

> **Module**: Module 4 -- Claude Code & Ollama
> **Estimated Time**: 45 minutes
> **Difficulty**: Beginner/Intermediate

## Overview

Before diving into local model setup, you need to understand why organizations run models locally. This lesson covers Ollama, the motivations for local deployment (security, cost, governance, resilience), and how to evaluate when local models are the right choice.

## Learning Objectives

- Explain what Ollama is and what problem it solves
- Articulate the four primary reasons for local model deployment
- Compare local vs. cloud model tradeoffs
- Identify use cases where local models are essential

## Prerequisites

- Completed Modules 1-3
- Basic understanding of how LLMs work (from Module 1, Lesson 1)

## Content

### Section 1: What Is Ollama?

**Ollama** is an open-source tool for running large language models locally. It provides:

- A simple CLI for downloading and running models
- An OpenAI-compatible REST API
- Support for a wide range of models (Llama, Qwen, Mistral, Gemma, and more)
- GPU acceleration on supported hardware
- Model management (download, update, remove)

### Section 2: Why Local Models?

**1. Security Concerns**

When you send code to a cloud API, that code leaves your network. For organizations working with proprietary code, trade secrets, or regulated data, this is a risk:

- Sensitive code patterns could be logged or stored by the API provider
- API calls traverse the internet, creating exposure points
- Compliance requirements (HIPAA, SOC 2, FedRAMP) may prohibit external data transmission

Local models keep all data on your machine or within your network.

**2. Cost Control**

Cloud API pricing is usage-based. For teams that make thousands of requests daily, costs accumulate quickly. Local models have:

- Zero per-request cost after hardware investment
- Predictable, fixed costs (hardware + electricity)
- No surprise bills from unexpected usage spikes

**3. Governance**

Organizations need control over which models are used, how they are configured, and what data they process:

- Model versioning: pin a specific model version for reproducibility
- Data retention: full control over what is stored and for how long
- Audit trails: complete visibility into all model interactions
- Policy enforcement: restrict model capabilities at the infrastructure level

**4. Resilience**

Cloud services have outages. Local models provide:

- No dependency on external API availability
- No network latency
- Offline capability for air-gapped environments
- Guaranteed availability during internet disruptions

### Section 3: Local vs. Cloud Tradeoffs

| Factor | Local Models | Cloud APIs |
|--------|-------------|------------|
| Setup complexity | Higher | Lower |
| Model quality | Good (smaller models) | Best (largest models) |
| Cost per request | Zero (after hardware) | Variable |
| Privacy | Full control | Depends on provider |
| Availability | Always available | Depends on network |
| Hardware requirements | Significant (8-64 GB RAM) | None |
| Model updates | Manual | Automatic |

### Section 4: When to Choose Local

- You work with proprietary or regulated code
- You need offline or air-gapped operation
- You want predictable, fixed costs at scale
- You need full control over model versions and data

**When cloud is better:**

- You need the best possible model quality (GPT-4, Claude Opus)
- You have limited local hardware
- Setup simplicity is a priority
- You need the latest model improvements immediately

## Knowledge Check

1. Name the four primary reasons organizations run models locally.
2. What is the main quality tradeoff when using local models vs. cloud APIs?
3. Give an example of a compliance requirement that might mandate local model deployment.
4. What does "air-gapped environment" mean, and why are local models necessary there?

## Key Takeaways

- Ollama makes it straightforward to download and run language models locally
- Security, cost, governance, and resilience are the four pillars of the local model case
- Local models trade some quality for full control over data and costs
- The choice between local and cloud is not binary -- many teams use both for different purposes

## Additional Resources

- [Ollama Official Site](https://ollama.com/) - Documentation and model library
- [Ollama Model Library](https://ollama.com/library) - Available models

## Next Steps

- **Next Lesson**: [Setting Up Ollama](02-setting-up-ollama.md)

---
**Navigation**: [Module Overview](../module-overview.md) | [Next Lesson: Setting Up Ollama →](02-setting-up-ollama.md)

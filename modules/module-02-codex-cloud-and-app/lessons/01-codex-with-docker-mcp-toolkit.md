# Lesson 1: Codex with Docker MCP Toolkit

> **Module**: Module 2 -- Codex Cloud & App
> **Estimated Time**: 60 minutes
> **Difficulty**: Intermediate

## Overview

The Docker MCP Toolkit allows you to package MCP servers as Docker containers and connect them to coding assistants like Codex. This lesson covers what the toolkit is, how to set it up, and walks through a real-world demo of automated browser testing and performance analysis.

## Learning Objectives

- Explain what Docker MCP Toolkit is and why it exists
- Set up Docker MCP Toolkit and connect it to Codex
- Configure and run MCP servers as Docker containers
- Apply MCP tools to a real-world development scenario

## Prerequisites

- Docker Desktop installed and running
- Codex CLI configured (Module 1)
- Basic Docker knowledge (images, containers, volumes)

## Content

### Section 1: What Is Docker MCP Toolkit?

The Docker MCP Toolkit is a collection of pre-built MCP servers packaged as Docker containers. It solves a practical problem: MCP servers often require specific runtimes, dependencies, and configurations that can conflict with your local environment. By running them in containers, you get:

- **Isolation**: Each MCP server runs in its own container
- **Portability**: The same configuration works on any machine with Docker
- **Security**: Containers limit what the MCP server can access on your host
- **Easy management**: Start, stop, and update servers with standard Docker commands

### Section 2: Setup

**Step 1: Install Docker MCP Toolkit**

```bash
# Pull the toolkit
docker pull mcp/toolkit

# Verify
docker run --rm mcp/toolkit --version
```

**Step 2: Configure MCP servers**

Create a configuration file that specifies which MCP servers to run:

```yaml
# mcp-config.yaml
servers:
  github:
    image: mcp/github
    env:
      GITHUB_TOKEN: ${GITHUB_TOKEN}
  filesystem:
    image: mcp/filesystem
    volumes:
      - ./project:/workspace
  playwright:
    image: mcp/playwright
```

**Step 3: Connect to Codex**

Configure Codex to use the Docker MCP Toolkit servers by updating your project's `.codex/mcp.json`:

```json
{
  "servers": {
    "github": {
      "command": "docker",
      "args": ["run", "--rm", "-e", "GITHUB_TOKEN", "mcp/github"]
    }
  }
}
```

### Section 3: Real-World Demo -- Automated Browser Testing

One powerful application of MCP Toolkit is connecting Codex to a browser automation tool like Playwright. This enables Codex to:

- Open a web page and take screenshots
- Run performance audits
- Test user interactions
- Verify visual regressions

See the full demo at: [Automated Browser Testing and Performance Analysis](https://www.docker.com/blog/how-to-set-up-gemini-cli-with-mcp-toolkit/)

**Example workflow:**

```bash
codex "Use the Playwright MCP server to:
1. Navigate to https://example.com
2. Take a screenshot of the homepage
3. Run a performance audit
4. Report the page load time, largest contentful paint, and any accessibility issues"
```

This demonstrates the power of MCP: Codex has no built-in browser capabilities, but through MCP it can leverage Playwright to interact with web pages.

## Knowledge Check

1. What problem does Docker MCP Toolkit solve that running MCP servers locally does not?
2. How do you connect a Docker MCP server to Codex CLI?
3. Name two benefits of running MCP servers as Docker containers.
4. Give an example of a task that becomes possible when Codex is connected to a Playwright MCP server.

## Key Takeaways

- Docker MCP Toolkit packages MCP servers as isolated, portable Docker containers
- Configuration is straightforward: define servers in a config file and point Codex to them
- The toolkit dramatically expands what Codex can do by connecting it to browsers, databases, APIs, and other external tools
- Real-world applications include automated browser testing, performance analysis, and cross-service workflows

## Additional Resources

- [How to add MCP Servers to OpenAI's Codex with Docker MCP Toolkit](https://www.docker.com/blog/connect-codex-to-mcp-servers-mcp-toolkit/) - Official blog post
- [How to Use Docker MCP Catalog and Toolkit](https://www.youtube.com/watch?v=6I2L4U7Xq6g) - Video tutorial
- [Automated Browser Testing Demo](https://www.docker.com/blog/how-to-set-up-gemini-cli-with-mcp-toolkit/) - Real-world walkthrough

## Next Steps

- **Practice**: Set up one MCP server with Docker and connect it to Codex
- **Next Lesson**: [Codex Cloud Platform](02-codex-cloud-platform.md)

---
**Navigation**: [Module Overview](../module-overview.md) | [Next Lesson: Codex Cloud →](02-codex-cloud-platform.md)

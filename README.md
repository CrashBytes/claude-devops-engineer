# DevOps Engineer — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as a DevOps Engineer. Generates CI/CD pipelines, plans deployment strategies, manages infrastructure as code, and configures monitoring.

## Commands

| Command | Description |
|---|---|
| `/pipeline` | Generate a production-ready CI/CD pipeline for GitHub Actions or GitLab CI |
| `/deploy-strategy` | Plan a deployment strategy (blue-green, canary, rolling) with runbooks |

## Skill Capabilities

- CI/CD pipeline generation (GitHub Actions, GitLab CI)
- Deployment strategies (rolling, blue-green, canary)
- Infrastructure as code (Terraform, Pulumi, CloudFormation)
- Docker and Kubernetes configuration
- Monitoring and observability (USE method, RED method)
- SLO/SLI/SLA definition
- Incident response and on-call runbooks
- Cloud architecture (AWS, GCP, Azure)

## Installation

```bash
/plugin install devops-engineer@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-devops-engineer
```

## MCP Integrations

Connect development and infrastructure tools:

| Platform | Setup |
|---|---|
| GitHub | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| GitLab | `claude mcp add gitlab -- npx -y @modelcontextprotocol/server-gitlab` |
| Azure DevOps | `claude mcp add azure-devops -- npx -y @microsoft/azure-devops-mcp-server` |
| Jira | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0

# Cloud Assist CLI

CLI wrapper for [Gemini Cloud Assist MCP Server](https://cloud.google.com/gemini/docs/geminicloudassist/reference/mcp).

## Setup

```bash
# Install
chmod +x cloud-assist
sudo ln -sf $(pwd)/cloud-assist /usr/local/bin/cloud-assist

# Authenticate
gcloud auth login

# Set default project
export GCA_PROJECT=your-project-id
```

## Required GCP APIs

```bash
gcloud services enable \
  geminicloudassist.googleapis.com \
  cloudaicompanion.googleapis.com \
  designcenter.googleapis.com \
  cloudasset.googleapis.com \
  monitoring.googleapis.com \
  recommender.googleapis.com
```

## Required IAM Roles

```bash
gcloud projects add-iam-policy-binding $PROJECT \
  --member="user:you@domain.com" \
  --role="roles/geminicloudassist.user"
```

## Usage

```bash
# General questions
cloud-assist "What services are enabled in my project?"

# Troubleshooting
cloud-assist -i "Why is my Cloud Run service returning 503?"

# Cost optimization
cloud-assist -c "What are my most expensive resources?"

# Infrastructure design
cloud-assist -d "Design a 3-tier web app with Cloud SQL and Cloud Run"

# Multi-turn (automatic - context is preserved between calls)
cloud-assist "List my VMs"
cloud-assist "Which one has the highest CPU?"

# New conversation
cloud-assist --new "Start fresh question"
```

## MCP Config

For Claude Desktop, VS Code, or other MCP clients, use `mcp-config.json`:

```json
{
  "mcpServers": {
    "gemini-cloud-assist": {
      "url": "https://geminicloudassist.googleapis.com/mcp",
      "headers": {
        "x-goog-user-project": "your-project-id"
      }
    }
  }
}
```

Auth is handled via `gcloud auth application-default login`.

## Tools Available

| Tool | Flag | Description |
|------|------|-------------|
| `ask_cloud_assist` | (default) | General GCP questions, triage, operations |
| `investigate_issue` | `-i` | Root cause analysis, troubleshooting, diagnostics |
| `optimize_costs` | `-c` | Cost analysis, idle resources, billing |
| `design_infra` | `-d` | Architecture design, Terraform, gcloud commands |
| `invoke_operation` | — | GKE apply/patch (via ask_cloud_assist) |

## License

MIT

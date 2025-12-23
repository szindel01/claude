# CLAUDE.MD

This file provides context and guidelines for AI assistants working on this project.

## Project Overview

**Project Name:** claude
**Description:** Project with n8n workflow automation integration via MCP server

## Project Structure

```
.
├── .mcp.json          # MCP server configuration for n8n integration
├── .env.example       # Example environment variables
├── .gitignore         # Git ignore rules
├── README.md          # Project documentation
└── CLAUDE.MD          # This file - AI assistant context
```

## Development Guidelines

### Code Style
- [Add your code style preferences here]
- [Specify formatting rules, naming conventions, etc.]

### Testing
- [Describe how to run tests]
- [Specify test coverage requirements]

### Git Workflow
- Branch naming: Use descriptive names (e.g., `feature/add-login`, `fix/bug-123`)
- Commit messages: Use clear, descriptive messages in imperative mood
- Always test before committing

## Architecture

[Describe your project's architecture, key components, and design patterns]

## Key Technologies

- **n8n**: Workflow automation platform (https://n8n.szmedia.fr)
- **MCP (Model Context Protocol)**: Enables AI assistant access to n8n workflows
- **n8n-mcp**: NPX package for n8n MCP server integration

## Important Context

### Things to Know
- [Add any specific patterns or conventions used in this project]
- [Note any gotchas or common pitfalls]

### Development Environment

**Prerequisites:**
- Node.js and npm (for n8n-mcp package)
- Access to n8n instance at https://n8n.szmedia.fr
- n8n API key

**Environment Setup:**
1. Copy `.env.example` to `.env`
2. Get your n8n API key:
   - Log in to https://n8n.szmedia.fr
   - Go to Settings → API
   - Create new API key
   - Copy the key
3. Add your API key to `.env`:
   ```bash
   N8N_API_KEY=your_actual_api_key_here
   ```
4. Load environment variables:
   ```bash
   export N8N_API_KEY=$(grep N8N_API_KEY .env | cut -d '=' -f2)
   ```

## Common Tasks

### Setup MCP Server
```bash
# 1. Install dependencies (n8n-mcp will be installed on first use via npx)
# 2. Set up environment variables
cp .env.example .env
# Edit .env and add your N8N_API_KEY

# 3. Load environment variables
export N8N_API_KEY=$(grep N8N_API_KEY .env | cut -d '=' -f2)

# 4. Start Claude Code (MCP server will auto-connect)
claude code
```

### Verify MCP Connection
```bash
# Within Claude Code, use the /mcp command to check status
/mcp
```

### Managing n8n Workflows
Once the MCP server is connected, Claude Code can:
- List and read n8n workflows
- Get node documentation
- View workflow properties
- Access n8n API resources

**Safety Note:** Always test workflow changes in a development environment first.

## Resources

- [n8n Instance](https://n8n.szmedia.fr) - Your n8n workflow automation platform
- [n8n-mcp Documentation](https://github.com/czlonkowski/n8n-mcp) - MCP server implementation
- [MCP Protocol Documentation](https://code.claude.com/docs/en/mcp.md) - Model Context Protocol guide

## Notes for AI Assistants

- Always read existing code before making changes
- Follow the project's established patterns and conventions
- Write tests for new features
- Update documentation when making significant changes
- Ask for clarification when requirements are ambiguous

### n8n MCP Integration
- The MCP server provides direct access to n8n workflows at https://n8n.szmedia.fr
- Available via tools prefixed with `mcp__n8n-workflows__`
- Never modify production workflows directly - always use development/staging first
- Respect workflow ownership and test thoroughly before making changes

---

*Last updated: 2025-12-23*

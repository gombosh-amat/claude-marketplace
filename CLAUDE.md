# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Claude Code plugin repository containing custom skills for Genesis DevOps workflows. The repository provides specialized skills that extend Claude Code's capabilities for:
- Creating MCP (Model Context Protocol) servers
- Managing Jira-based git worktree workflows
- Generating high-level design documents from Confluence templates
- Fetching web information through Copilot CLI

## Repository Structure

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Plugin marketplace configuration
├── plugins/
│   └── genesis-devops/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin metadata (name, description, version, author)
│       └── skills/               # Collection of skill definitions
│           ├── mcp-builder/
│           │   └── SKILL.md      # Skill for building MCP servers with FastMCP
│           ├── jira-worktree/
│           │   └── SKILL.md      # Skill for creating git worktrees from Jira issues
│           ├── create_high_level_design/
│           │   └── SKILL.md      # Skill for generating Genesis HLD documents
│           └── get_info_from_web/
│               └── SKILL.md      # Skill for web info retrieval via Copilot CLI
└── README.md
```

## Skills Architecture

### Skill Definition Format

Skills are defined in `SKILL.md` files that contain:
- **Description**: Brief overview of skill functionality
- **Usage**: Command syntax and examples
- **Instructions**: Step-by-step implementation guide for Claude Code
- **Error Handling**: Specific error scenarios and recovery steps
- **Notes**: Dependencies, prerequisites, and important considerations

### Available Skills

1. **mcp-builder** (`/mcp-builder`)
   - Purpose: Build Model Context Protocol servers using FastMCP framework
   - Tech Stack: Python 3.12+, FastMCP, environment-based configuration
   - Creates: Complete MCP server with proper project structure, documentation, and Claude Code integration
   - Key Pattern: Single-file or modular structure, decorator-based tools, comprehensive error handling

2. **jira-worktree** (`/jira-worktree <issue-key>`)
   - Purpose: Create git worktrees for Jira work items
   - Dependencies: Atlassian MCP server configuration
   - Workflow: Fetches Jira issue → Creates branch → Sets up worktree → Provides session instructions
   - Branch naming: `feature-{key}-{summary}` or `bug-{key}-{summary}`
   - Worktree location: `../worktrees/{repo-name}-{branch-name}`

3. **create_high_level_design** (`/create_high_level_design`)
   - Purpose: Generate High Level Solution Design documents from Genesis Confluence template
   - Template: Fetched from Confluence (Cloud ID: c27ef8e0-879a-4782-9b9a-878d7553ce98, Page ID: 969900033)
   - Sections: Overview, Terms, Problem/Solution Statements, Requirements, Architecture, Test Plan, etc.
   - Output: Markdown file with Confluence-ready formatting

4. **get_info_from_web** (`/get_info_from_web <prompt>`)
   - Purpose: Fetch external web information when direct web access is blocked
   - Implementation: Calls `/home/e194605/copilot.sh -p "{prompt}"`
   - Use Case: Workaround for restricted web access in Claude Code environment

## MCP Server Development Standards

When building MCP servers (via `/mcp-builder`), follow these conventions:

### Project Setup
- **Python Version**: 3.12+
- **Virtual Environment**: Always use `.venv/` (gitignored)
- **Framework**: FastMCP with decorator-based tool definitions
- **Configuration**: Environment variables with sensible defaults

### File Structure
```
project_root/
├── server_name.py          # Main implementation
├── requirements.txt        # Dependencies (always include fastmcp)
├── .env.example           # Environment variable template with defaults
├── README.md              # Complete documentation with Claude Code integration
└── .venv/                 # Virtual environment (excluded from git)
```

### Code Patterns
- Use `@mcp.tool()` decorator for all tools
- Type hints for all parameters
- Optional parameters default to environment variables
- Return error strings (don't raise exceptions to Claude)
- Comprehensive docstrings with Args and Returns sections

### Documentation Requirements
- Installation instructions with venv setup
- Configuration section documenting all environment variables
- Claude Code integration example (JSON configuration)
- Natural language usage examples for each tool
- Architecture section explaining design decisions

## Git Workflow Integration

### Jira-Based Development
The `/jira-worktree` skill automates the workflow:
1. Fetch issue details from Atlassian
2. Create branch with sanitized naming convention
3. Set up worktree in `../worktrees/` directory
4. Provide command to start new Claude Code session in worktree

### Branch Naming Convention
- Stories: `feature-{JIRA-KEY}-{sanitized-summary}`
- Bugs: `bug-{JIRA-KEY}-{sanitized-summary}`
- Summary: lowercase, hyphenated, max 50 chars total

## Dependencies

### Required MCP Servers
- **Atlassian MCP**: Required for `jira-worktree` and `create_high_level_design` skills
  - Provides access to Jira issues and Confluence pages
  - Must be configured in user's Claude Code settings

### External Tools
- **Copilot CLI**: `/home/e194605/copilot.sh` for web information retrieval
- **Git**: Required for worktree management
- **Python 3.12+**: For MCP server development

## Plugin Development

### Adding New Skills
1. Create directory under `plugins/genesis-devops/skills/{skill-name}/`
2. Write `SKILL.md` following the established format:
   - Clear description and usage examples
   - Detailed step-by-step instructions for Claude Code
   - Error handling guidance
   - Dependencies and prerequisites
3. Update plugin metadata if needed

### Plugin Metadata
- `plugins/genesis-devops/.claude-plugin/plugin.json`: Contains name, description, version, and author
- `.claude-plugin/marketplace.json`: Lists available plugins with sources

## Important Patterns

### Error Handling in Skills
- Always check for tool availability before use
- Provide clear, actionable error messages
- Offer alternative approaches when primary method fails
- Use AskUserQuestion for ambiguous situations

### Environment Configuration
- All configuration through environment variables
- Always provide `.env.example` with documentation
- Include sensible defaults in code
- Document default values in comments

### Documentation Standards
- Use markdown formatting for all documentation
- Include practical examples in natural language
- Document integration points clearly
- Keep "big picture" focus in CLAUDE.md, avoid listing every file

## Genesis Confluence Template Structure

When generating high-level design documents:
- Fetch template from Confluence (Page ID: 969900033)
- Follow section structure: Overview → Requirements → Assumptions → Architecture → Planning → Testing
- Use placeholders `[TO BE FILLED]` for missing information
- Generate diagrams as placeholders with `[Add diagram here]` notes
- Save as `high_level_design_<timestamp>.md`
- Optionally create page directly in Confluence

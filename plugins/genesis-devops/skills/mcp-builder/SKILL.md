# MCP Builder Skill

Build Model Context Protocol (MCP) servers using FastMCP framework with best practices and proven patterns.

## What This Skill Does

This skill guides you through building a complete MCP server implementation with:
- FastMCP framework setup
- Python virtual environment with Python 3.12
- Environment-based configuration
- Proper project structure
- Comprehensive documentation
- Best practices for error handling

## When to Use

Trigger this skill when you need to:
- Build a new MCP server from scratch
- Create tools that Claude Code can use
- Expose functionality as MCP tools
- Integrate services with Claude Code

## Infrastructure Specifications

### Technology Stack
- **Python Version**: 3.12+
- **MCP Framework**: FastMCP (decorator-based)
- **Configuration**: Environment variables with sensible defaults
- **Project Structure**: Single-file or modular based on complexity

### Project Setup Pattern

1. **Directory Structure**:
   ```
   project_root/
   ├── server_name.py          # Main MCP server implementation
   ├── requirements.txt         # Python dependencies
   ├── .env.example            # Environment variable template
   ├── README.md               # Complete documentation
   └── .venv/                  # Virtual environment (gitignored)
   ```

2. **Virtual Environment Setup**:
   ```bash
   python3.12 -m venv .venv
   .venv/bin/pip install fastmcp
   ```

3. **Dependencies**:
   - Always use `fastmcp` as the core dependency
   - Add additional libraries as needed
   - Pin versions in production

### Code Structure Template

```python
#!/usr/bin/env python3
"""
[Server Name] MCP Server
[Brief description of what this server does]
"""

import os
from fastmcp import FastMCP

# Initialize FastMCP server
mcp = FastMCP("[Server Display Name]")

# Configuration from environment variables
CONFIG_VAR_1 = os.getenv("CONFIG_VAR_1", "default_value")
CONFIG_VAR_2 = os.getenv("CONFIG_VAR_2", "default_value")


@mcp.tool()
def tool_name(
    param1: str,
    param2: str,
    optional_param: str = None
) -> str:
    """
    Brief description of what this tool does.

    Args:
        param1: Description of param1
        param2: Description of param2
        optional_param: Description of optional param

    Returns:
        Success message or result description
    """
    try:
        # Use default if optional param not provided
        if optional_param is None:
            optional_param = CONFIG_VAR_1

        # Implementation logic here
        result = perform_operation(param1, param2, optional_param)

        return f"Operation completed successfully: {result}"

    except SpecificException as e:
        return f"Error: Specific error message: {e}"
    except Exception as e:
        return f"Error: Failed to complete operation: {e}"


if __name__ == "__main__":
    mcp.run()
```

### Environment Configuration Pattern

**.env.example**:
```bash
# [Configuration Category]
# Description of what this configures
# Default: default_value
CONFIG_VAR_1=default_value

# [Another Configuration]
# Description with usage examples
# Examples:
#   CONFIG_VAR_2=value1
#   CONFIG_VAR_2=value2
# Default: default_value
CONFIG_VAR_2=default_value
```

### Documentation Structure (README.md)

```markdown
# [Server Name] MCP Server

[Brief description and motivation]

## Features

- Feature 1
- Feature 2
- Feature 3

## Installation

1. **Clone or navigate to the repository:**
   ```bash
   cd /path/to/project
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment (optional):**
   ```bash
   cp .env.example .env
   # Edit .env to customize settings if needed
   ```

## Configuration

Environment variables:
- `VAR_1`: Description (default: `value`)
- `VAR_2`: Description (default: `value`)

## Claude Code Integration

```json
{
  "mcpServers": {
    "server-name": {
      "command": "/path/to/project/.venv/bin/python",
      "args": ["/path/to/project/server_name.py"],
      "env": {
        "VAR_1": "custom_value",
        "VAR_2": "custom_value"
      }
    }
  }
}
```

## Available Tools

### `tool_name`

Description of what the tool does.

**Parameters:**
- `param1` (type, required): Description
- `param2` (type, required): Description
- `optional_param` (type, optional): Description (default: from environment)

**Example usage:**
```
Natural language example of how to use the tool
```

## Usage Examples

### Example 1
```
Natural language command example
```

### Example 2
```
Natural language command example
```

## Testing

### Manual Testing

1. **Run the server standalone:**
   ```bash
   python server_name.py
   ```

2. **Test with Claude Code:**
   Add to configuration and test each tool

## Architecture

Brief description of implementation approach and key design decisions.
```

### Best Practices

1. **Keep It Simple**:
   - Single file implementation for simple servers (~100-200 lines)
   - Only add complexity when truly needed
   - Avoid over-engineering

2. **Environment-Based Configuration**:
   - All configuration through environment variables
   - Sensible defaults for all settings
   - Clear documentation in .env.example

3. **Error Handling**:
   - Return error strings, don't raise exceptions to Claude
   - Provide helpful, actionable error messages
   - Catch specific exceptions before generic ones

4. **Tool Design**:
   - Use `@mcp.tool()` decorator for all tools
   - Clear, descriptive docstrings
   - Type hints for all parameters
   - Optional parameters with defaults from environment

5. **Documentation**:
   - Comprehensive README with examples
   - Clear installation instructions
   - Claude Code integration examples
   - Usage examples in natural language

6. **Version Control**:
   - Exclude `.venv/`, `__pycache__/`, `*.pyc` from git
   - Include `.env.example` (never `.env`)
   - Meaningful commit messages

## Implementation Workflow

1. **Planning Phase**:
   - Define the server's purpose and tools
   - Identify required configuration
   - Plan tool parameters and behavior

2. **Setup Phase**:
   - Create project directory
   - Set up Python 3.12 virtual environment
   - Create requirements.txt with fastmcp

3. **Implementation Phase**:
   - Write server_name.py with FastMCP
   - Implement tools with proper error handling
   - Add environment configuration

4. **Documentation Phase**:
   - Create comprehensive README.md
   - Document all tools and parameters
   - Add usage examples
   - Create .env.example

5. **Testing Phase**:
   - Test server startup
   - Test each tool individually
   - Test with Claude Code integration
   - Verify error handling

6. **Deployment Phase**:
   - Commit to version control
   - Add to Claude Code configuration
   - Test in real usage scenarios

## Example: Creating a New MCP Server

When creating a new MCP server:

1. Ask for server purpose and functionality
2. Create project directory structure
3. Set up Python 3.12 virtual environment
4. Create requirements.txt with fastmcp
5. Implement server with proper patterns:
   - FastMCP initialization
   - Environment configuration
   - Tool decorators with proper signatures
   - Error handling
6. Create .env.example with all config options
7. Write comprehensive README.md
8. Test implementation
9. Commit and document

## Configuration File Patterns

### Claude Code MCP Configuration

**User-level** (`~/.claude/mcp_config.json`):
```json
{
  "mcpServers": {
    "server-name": {
      "command": "/absolute/path/to/.venv/bin/python",
      "args": ["/absolute/path/to/server_name.py"],
      "env": {
        "CONFIG_VAR": "value"
      }
    }
  }
}
```

**Project-level** (`.claude/mcp_config.json`):
```json
{
  "mcpServers": {
    "server-name": {
      "command": "/absolute/path/to/.venv/bin/python",
      "args": ["/absolute/path/to/server_name.py"]
    }
  }
}
```

## Key Principles

- **Simplicity**: Start simple, add complexity only when needed
- **Robustness**: Proper error handling and user-friendly messages
- **Documentation**: Clear docs with natural language examples
- **Environment Config**: All settings via environment variables
- **Testing**: Always test before committing
- **Best Practices**: Follow Python and FastMCP conventions

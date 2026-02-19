# Jira Worktree Setup

Create a git worktree for a Jira work item.

## Description

This skill extracts information from a Jira issue, creates a git branch named after the issue, sets up a git worktree, and provides instructions to start a new Claude Code session in the worktree directory.

## Usage

```
/jira-worktree <issue-key>
```

Example:
```
/jira-worktree PROJ-123
```

## Instructions

When this skill is invoked:

1. **Extract the issue key** from the arguments (e.g., "PROJ-123")

2. **Fetch Atlassian Cloud ID**:
   - Call `mcp__atlassian__getAccessibleAtlassianResources` to get the cloud ID
   - Store the first available cloud ID for subsequent calls

3. **Fetch Jira issue details**:
   - Call `mcp__atlassian__getJiraIssue` with the cloud ID and issue key
   - Extract the issue summary and type
   - Display the issue information to the user (key, summary, type, status)

4. **Check git repository**:
   - Verify the current directory is a git repository using `git rev-parse --git-dir`
   - If not in a git repo, ask the user to navigate to a git repository first and exit
   - Get the current branch name using `git rev-parse --abbrev-ref HEAD`

5. **Create branch name**:
   - Format in case of story: `feature-{issue-key}-{sanitized-summary}`
   - Format in case of bug: `bug-{issue-key}-{sanitized-summary}`
   - Sanitize the summary by:
     - Converting to lowercase
     - Replacing spaces with hyphens
     - Removing special characters (keep only alphanumeric and hyphens)
     - Limiting to 50 characters total for the branch name
   - Example: `feature-PROJ-123-add-user-authentication`

6. **Check if branch exists**:
   - Run `git branch --list {branch-name}` to check if branch already exists
   - If branch exists, ask user if they want to:
     - Use existing branch
     - Create with a different name (append timestamp)
     - Cancel operation

7. **Get repository name**:
   - Get the repository root directory: `git rev-parse --show-toplevel`
   - Extract the repository name from the root directory path (basename)
   - Example: if root is `/home/user/my-repo`, the repo name is `my-repo`

8. **Create git branch**:
   - Create a new branch from the current branch: `git branch {branch-name}`
   - Confirm branch creation

9. **Create worktree directory**:
   - Create worktree path: `../worktrees/{repo-name}-{branch-name}`
   - Run `git worktree add ../worktrees/{repo-name}-{branch-name} {branch-name}`
   - Verify worktree creation with `git worktree list`

10. **Display completion message**:
   ```
   ✓ Jira issue: {issue-key} - {summary}
   ✓ Branch created: {branch-name}
   ✓ Worktree created at: {absolute-worktree-path}

   To start working on this issue in a new Claude Code session, run:

   cd {absolute-worktree-path} && claude

   Or open a new terminal and run:
   claude {absolute-worktree-path}
   ```

## Error Handling

- If the Atlassian MCP server is not configured, inform the user to set it up
- If the issue key is not found, display an error and suggest checking the key
- If git commands fail, display the error and suggest remediation steps
- If worktree directory already exists, ask user whether to remove and recreate or use a different path

## Notes

- This skill requires the Atlassian MCP server to be configured
- The current directory must be inside a git repository
- Worktrees are created in a `../worktrees/` directory relative to the repository root
- Worktree folder names are prefixed with the repository name (e.g., `../worktrees/my-repo-feature-PROJ-123-summary`)
- The skill does not automatically start a new Claude Code session - it provides instructions for the user

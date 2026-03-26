# Create DevOps RFR

Create a Request for Requirement (RFR) in the GENBR Jira project for DevOps/Genesis.

## Description

This skill creates a high-priority RFR (Request for Requirement) work item in the GENBR Jira project with pre-configured defaults for DevOps team workflows. It automatically sets the product to "DevOps → Genesis" and assigns to Evgeni Mermelstein by default.

## Usage

```
/create-devops-rfr
```

The skill will prompt you for:
- Summary (title) of the RFR
- Description of the requirement
- Optional: Custom assignee (defaults to Evgeni Mermelstein)
- Optional: Custom priority (defaults to High)

## Instructions

When this skill is invoked:

1. **Get Atlassian Cloud ID**:
   - Call `mcp__atlassian__getAccessibleAtlassianResources` to get the cloud ID
   - Use cloud ID: `c27ef8e0-879a-4782-9b9a-878d7553ce98` (pdc-amat-prod.atlassian.net)

2. **Prompt user for RFR details**:
   - Ask for the **summary** (title) of the RFR
     - This should be a clear, concise title (e.g., "Create RFR for retention database tool")
   - Ask for the **description** of the requirement
     - This should explain what needs to be done and why
     - Mention if this is HIGH PRIORITY in the description if applicable
   - Ask if they want to use the default assignee (Evgeni Mermelstein) or specify someone else
   - Ask if they want to use the default priority (High) or specify different priority

3. **Lookup assignee if custom**:
   - If user specifies a different assignee, use `mcp__atlassian__lookupJiraAccountId` to find their account ID
   - Default assignee: Evgeni Mermelstein (accountId: `712020:ba69c7c1-80d4-4eea-b0c0-14505085eb2d`)

4. **Create the RFR issue**:
   - Use `mcp__atlassian__createJiraIssue` with the following parameters:
     - `cloudId`: `c27ef8e0-879a-4782-9b9a-878d7553ce98`
     - `projectKey`: `GENBR`
     - `issueTypeName`: `Request for Requirement`
     - `summary`: User-provided summary
     - `description`: User-provided description
     - `contentFormat`: `markdown`
     - `additional_fields`:
       ```json
       {
         "priority": {"name": "High"},
         "customfield_11144": {
           "value": "DevOps",
           "child": {"value": "Genesis"}
         }
       }
       ```
   - Note: `customfield_11144` is the Product field (cascading select with parent "DevOps" and child "Genesis")

5. **Assign the issue**:
   - Use `mcp__atlassian__editJiraIssue` to assign the issue
   - Set assignee to the chosen account ID
   - Issue key will be returned from the create call (e.g., GENBR-254)

6. **Display success message**:
   ```
   ✓ RFR created successfully!

   Issue: GENBR-XXX
   Summary: {summary}
   Priority: {priority}
   Product: DevOps → Genesis
   Assigned to: {assignee name}
   Status: New

   View the issue at: https://pdc-amat-prod.atlassian.net/browse/GENBR-XXX
   ```

## Default Values

- **Project**: GENBR (Genesis Backlog Requirement)
- **Issue Type**: Request for Requirement (RFR)
- **Product**: DevOps → Genesis
- **Assignee**: Evgeni Mermelstein (evgeni_mermelstein@amat.com)
- **Priority**: High
- **Status**: New (automatically set by Jira)

## Priority Options

Valid priority values:
- `Highest`
- `High`
- `Medium`
- `Low`
- `Lowest`

## Error Handling

- If the Atlassian MCP server is not configured, inform the user to set it up
- If the summary or description is missing, prompt the user for the required information
- If assignee lookup fails, inform the user and ask them to verify the name
- If issue creation fails due to missing required fields, display the error and guide the user
- If assignment fails, display the issue URL so user can manually assign

## Notes

- This skill requires the Atlassian MCP server to be configured and authenticated
- The Product field (customfield_11144) is a required cascading select field specific to GENBR project
- RFRs are typically high-priority items that need formal requirements documentation
- The issue will be created in "New" status by default
- Users can navigate to the issue URL to add additional details, attachments, or comments

# Create High Level Design

Generate a High Level Solution Design Document based on the Genesis template from Confluence.

## Description

This skill extracts the "High Level Solution Design Document Template - Genesis" from Confluence and creates a comprehensive high-level design document according to the structure and requirements defined in the template. It uses the plan and/or implementation details that were defined by Claude Code to populate the document. The output is formatted and ready to be posted to Confluence.

## Usage

```
/create_high_level_design [optional: path to plan file or task context]
```

Examples:
```
/create_high_level_design
/create_high_level_design ~/project/plan.md
/create_high_level_design --from-context
```

## Instructions

When this skill is invoked:

1. **Retrieve the Confluence Template**:
   - Use the Atlassian MCP tool to fetch the "High Level Solution Design Document Template - Genesis" page
   - Cloud ID: `c27ef8e0-879a-4782-9b9a-878d7553ce98`
   - Page ID: `969900033`
   - Content format: `markdown`
   - Parse the template structure and sections

2. **Gather Context Information**:
   - Check if there's a plan file in the current directory (e.g., `.claude/plan.md`, `PLAN.md`)
   - Look for recent implementation work in the conversation history
   - If a specific file path is provided as an argument, read that file
   - Check for related Jira epics/stories if available
   - Use TaskList to check for any active or completed tasks that provide context

3. **Extract Requirements from Context**:
   - Identify the problem statement from the plan or conversation
   - Extract the solution approach and technical details
   - Identify architectural components and their relationships
   - Note any dependencies, risks, or assumptions mentioned
   - Gather any test plans or deployment considerations

4. **Populate the Template**:
   Create a document following the Genesis template structure:

   **1. Overview or Introduction**:
   - Overall purpose of the development
   - Links to epics and relevant stories (if available)

   **1.1. Terms & Definitions**:
   - Technical terms and acronyms used in the solution

   **1.2. Problem Statement**:
   - Current issues and problems being addressed
   - What problems the solution should solve

   **1.3. Solution Statement**:
   - Brief description of the suggested solution
   - High-level overview without deep architectural details

   **2. Requirement Summary**:
   - Breakdown of requirements
   - Users, system requirements, expected load

   **3. Assumptions and Prerequisites**:
   - Foundational assumptions for the design
   - Prerequisites that must be in place
   - Milestone breakdown if applicable
   - Tech debt considerations

   **4. High-Level Design**:
   - Process flow diagrams and visualizations
   - Integration with other systems

   **4.1. Architectural Plan**:
   - Major components of the solution
   - How they fit in the overall system ecosystem
   - Connections and integrations between components

   **4.2. Application Modules**:
   - Core components
   - User interfaces and layers
   - Database layer
   - Business logic modules
   - APIs and external connections

   **4.3. Transactions and User Flows**:
   - User-system interactions
   - Business processes implemented

   **4.4. Risk and Dependencies**:
   - Cross-dependencies with other components
   - Customer/project impact
   - Breaking changes and mitigation plans

   **5. Planning**:
   - Implementation phases
   - Planned due dates
   - AI (Action Items) and Stories breakdown

   **6. Test Plan**:
   - Use cases to be tested
   - Positive and negative test scenarios
   - Performance/load tests
   - Integration tests with other systems
   - Rollback/recovery tests
   - Test ownership

   **7. Post Deployment**:
   - Placeholder for escaped bugs and issues
   - Future learning documentation

   **8. Videos and Documentation**:
   - PRD and requirements documents
   - Design review recordings
   - Links to relevant documentation

5. **Format for Confluence**:
   - Use proper markdown formatting
   - Add tables using markdown table syntax
   - Add placeholder sections for diagrams (mention "Add diagram here")
   - Ensure headings are properly hierarchical (#, ##, ###)
   - Include bullet points and numbered lists where appropriate

6. **Handle Missing Information**:
   - If critical information is missing, use placeholders like `[TO BE FILLED]`
   - Add comments in square brackets like `[Note: Add specific details here]`
   - Suggest sections that need stakeholder input
   - Use AskUserQuestion if clarification is needed for key sections

7. **Output the Document**:
   - Save the document to a file named `high_level_design_<timestamp>.md` in the current directory
   - Display a summary of the generated document
   - Provide instructions on how to post it to Confluence
   - Optionally offer to create the page directly in Confluence if the user wants

8. **Optional: Create Confluence Page**:
   - Ask the user if they want to create the page in Confluence
   - If yes, ask for the space ID and optional parent page ID
   - Use `mcp__atlassian__createConfluencePage` to create the page
   - Provide the URL to the created page

## Error Handling

- If the Confluence template page cannot be retrieved, inform the user and use a fallback structure
- If no context or plan is found, ask the user to provide more information
- If Atlassian MCP tools are not available, inform the user to check MCP server configuration
- If creating the Confluence page fails, save the document locally and provide instructions for manual upload

## Notes

- The generated document should be comprehensive but may require manual refinement
- Diagrams need to be added manually or using diagram generation tools
- Stakeholder review is recommended before publishing to Confluence
- The skill extracts context from Claude Code's planning and implementation work
- Links to Jira epics/stories should be validated and updated as needed
- The Genesis template emphasizes clarity, completeness, and stakeholder alignment

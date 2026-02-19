# Get Info from Web

Extract information from the external web using Copilot CLI as a workaround.

## Description

This skill uses the Copilot CLI with the `-p` flag to fetch information from external web sources when direct web access is blocked in Claude Code. It sends a prompt to Copilot and returns the retrieved information.

## Usage

```
/get_info_from_web <prompt describing what information to fetch>
```

Examples:
```
/get_info_from_web latest version of React
/get_info_from_web current weather in New York
/get_info_from_web latest news about AI developments
```

## Instructions

When this skill is invoked:

1. **Extract the prompt** from the arguments
   - The entire argument string is the prompt to send to Copilot CLI
   - If no prompt is provided, ask the user what information they want to retrieve

2. **Validate Copilot script availability**:
   - Check if `/home/e194605/copilot.sh` exists and is executable
   - If not available, inform the user that the copilot.sh script is missing

3. **Call Copilot script**:
   - Execute: `/home/e194605/copilot.sh -p "{prompt}"`
   - Use proper escaping for quotes in the prompt
   - Capture both stdout and stderr

4. **Process the response**:
   - Display the information returned by Copilot
   - If the command fails, show the error and suggest alternative approaches

5. **Format the output**:
   - Present the information clearly to the user
   - If the response is lengthy, consider summarizing key points
   - Indicate that the information came from Copilot CLI

## Error Handling

- If `/home/e194605/copilot.sh` is not found, inform the user that the script is missing
- If the script is not executable, suggest running `chmod +x /home/e194605/copilot.sh`
- If the command times out, inform the user and suggest retrying with a simpler prompt
- If the prompt contains special characters, ensure proper escaping

## Notes

- This is a workaround for when direct web access is blocked in Claude Code
- Uses the custom copilot.sh script at `/home/e194605/copilot.sh`
- The quality and accuracy of information depends on Copilot's capabilities
- Copilot may have usage limits or rate limiting
- The prompt should be clear and specific for best results

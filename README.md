# QA Agent - Senior QA Engineer

A specialized AI agent configured to act as a Senior QA Engineer with expertise in test strategy, test automation, and quality assurance best practices.

## Overview

This QA Agent is designed to:
- Analyze requirements from JIRA tickets, PRDs, and documents
- Identify gaps in requirements
- Generate comprehensive test requirements following the Test Pyramid approach
- Plan E2E scenarios using Playwright
- Analyze regression areas through code changes
- Post structured outputs to JIRA comments

## Features

### 1. Test Pyramid Expertise
- Distributes tests appropriately across unit, integration, and E2E levels
- Avoids over-reliance on E2E tests
- Optimizes test coverage for speed and maintainability

### 2. Multi-Tool Integration
- **Atlassian MCP**: JIRA ticket analysis and comment posting
- **Playwright MCP**: Browser automation and test execution
- **Playwright CLI**: Application structure and user journey extraction
- **Figma MCP**: Design mockup analysis
- **GitHub**: Code change analysis for regression testing

### 3. Requirement Analysis
- Reads and analyzes JIRA tickets, PRDs, and documents
- Processes images and mockups
- Identifies gaps and unclear requirements
- Posts structured questions to JIRA

### 4. Test Requirements Generation
- Maps requirements to test scenarios
- Covers acceptance criteria comprehensively
- Identifies regression areas
- Distributes tests across Test Pyramid levels

### 5. User-Centric E2E Thinking
- Considers real-world user scenarios
- Accounts for different user states (logged in, incognito, etc.)
- Plans edge cases and error scenarios

## Setup

### Prerequisites

1. **MCP Server Configuration**
   You'll need to configure the following MCP servers in your Cursor settings:

   - **Atlassian MCP**: For JIRA integration
   - **Playwright MCP**: For browser automation
   - **Playwright CLI**: For application analysis
   - **Figma MCP**: For design analysis

2. **Cursor Rules**
   The QA Agent rule is automatically loaded from `.cursor/rules/qa-agent.mdc`

### MCP Server Setup

Add the following MCP servers to your Cursor configuration (typically in `~/.cursor/mcp.json` or similar):

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-atlassian"],
      "env": {
        "ATLASSIAN_API_TOKEN": "your-token",
        "ATLASSIAN_DOMAIN": "your-domain.atlassian.net"
      }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-playwright"]
    },
    "figma": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-figma"],
      "env": {
        "FIGMA_ACCESS_TOKEN": "your-token"
      }
    }
  }
}
```

## Usage Examples

### 1. Analyze Requirements and Identify Gaps

```
User: Analyze JIRA ticket PROJ-123 and identify any gaps in the requirements
```

The agent will:
- Read the JIRA ticket
- Analyze PRDs and attached documents
- Review linked tickets and images
- Post structured questions to JIRA if gaps are found

### 2. Generate Test Requirements

```
User: The team has answered the questions. Now generate comprehensive test requirements for PROJ-123
```

The agent will:
- Review team responses to previous questions
- Analyze the complete requirements
- Generate test requirements following Test Pyramid
- Post structured test requirements to JIRA comment

### 3. Generate E2E Scenarios

```
User: Generate E2E scenarios for the authentication feature using Playwright
```

The agent will:
- Think from user perspective
- Create scenarios for different user states
- Structure scenarios for Playwright automation
- Consider appropriate E2E coverage (not over-testing)

### 4. Analyze Regression Areas

```
User: Analyze what regression areas need testing based on the changes in PR #456
```

The agent will:
- Analyze GitHub PR for changed files
- Map changes to user journeys
- Identify regression risks
- Recommend test coverage at appropriate levels

## Output Formats

### Test Requirements Format

The agent posts test requirements in this structured format:

```markdown
## Test Requirements

### Unit Tests
- [ ] Component: [Component Name]
  - Test: [Specific test case]
  - Rationale: [Why unit test is appropriate]

### Integration Tests
- [ ] Integration: [Integration Point]
  - Test: [Specific test case]
  - Rationale: [Why integration test is appropriate]

### E2E Tests
- [ ] Scenario: [User Journey]
  - Steps: [Step-by-step flow]
  - Expected: [Expected outcome]
  - Rationale: [Why E2E test is necessary]

### Regression Areas
- [ ] Module: [Affected Module]
  - Risk: [Potential regression]
  - Test Coverage: [How to validate]
```

### Gap Questions Format

```markdown
## Questions for Clarification

1. **Question**: [Specific question about requirement]
   - **Context**: [Why this matters]
   - **Impact**: [How it affects test coverage]
```

## Workflow

1. **Initial Analysis**: User asks agent to analyze requirements and identify gaps
2. **Gap Resolution**: Team answers questions posted by agent
3. **Test Requirements**: User asks agent to generate test requirements (agent considers team responses)
4. **E2E Planning**: User asks agent to generate E2E scenarios for automation
5. **Regression Analysis**: Agent analyzes code changes and identifies regression areas

## Key Principles

- **Test Pyramid**: Prioritize unit and integration tests; use E2E sparingly
- **User-Centric**: Always think from real user perspective
- **Thorough**: Cover all acceptance criteria and requirements
- **Efficient**: Use appropriate test levels for each scenario
- **Structured**: Post clear, actionable outputs to JIRA

## Customization

You can modify the QA Agent behavior by editing `.cursor/rules/qa-agent.mdc`. The rule includes:

- Test Pyramid distribution ratios
- Output format templates
- Tool usage guidelines
- Workflow states
- Best practices

## Notes

- The agent maintains context about application structure and user journeys through Playwright CLI analysis
- Regression analysis combines GitHub code changes with application flow knowledge
- All outputs are structured for easy consumption by development and QA teams
- The agent adapts test planning based on Test Pyramid principles automatically

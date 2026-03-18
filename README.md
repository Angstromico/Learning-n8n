# n8n Learning Repository

This repository contains my learning materials and practice workflows for n8n - a powerful workflow automation tool.

## About n8n

n8n is a fair-code licensed workflow automation tool that allows you to connect different services and automate processes without writing code. It provides a visual interface for creating workflows with hundreds of integrations.

## Repository Structure

```
n8n/
├── test/                      # Test workflows and experiments
│   ├── AI Test.json          # AI chat workflow with LangChain integration
│   └── Test Work.json        # Basic workflow testing data manipulation
└── README.md                 # This file
```

## Learning Objectives

- Understanding n8n workflow fundamentals
- Exploring different node types and integrations
- Building automation workflows for various use cases
- Learning advanced features like AI integration with LangChain

## Current Workflows

### AI Test Workflow
- **Purpose**: Demonstrates AI chat functionality using LangChain nodes
- **Components**:
  - Chat trigger for receiving messages
  - AI Agent with OpenAI GPT-3.5-turbo model
  - Buffer window memory for conversation context
- **Status**: Inactive (development/testing)

### Test Work Workflow
- **Purpose**: Basic workflow demonstrating data manipulation
- **Components**:
  - Manual trigger
  - Field editing with array assignment
  - Split out functionality
  - Webhook integration
- **Status**: Active

## Getting Started

1. **Install n8n**: Follow the official [n8n installation guide](https://docs.n8n.io/getting-started/installation/)
2. **Import Workflows**: 
   - Copy JSON files from the `test/` directory
   - Import them into your n8n instance
3. **Configure Credentials**: Set up necessary API credentials (e.g., OpenAI for AI workflows)

## Learning Resources

- [n8n Official Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [n8n YouTube Channel](https://www.youtube.com/c/n8nio)

## Contributing

This is a personal learning repository. Feel free to fork and adapt for your own n8n learning journey.

## License

This repository follows the same fair-code principles as n8n itself.

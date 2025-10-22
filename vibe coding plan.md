Create your Flow project with the standard directory structure:

flow-project/
├── .claude/
│   └── CLAUDE.md           # Project-wide AI instructions
├── cadence/
│   ├── .claude/
│   │   └── CLAUDE.md       # Cadence-specific instructions
│   ├── contracts/
│   ├── transactions/
│   └── scripts/
├── frontend/
│   ├── .claude/
│   │   └── CLAUDE.md       # Frontend-specific instructions
│   └── src/
├── flow.json               # Flow project configuration
└── package.json

3. Root CLAUDE.md Configuration

Placing CLAUDE.md in the root file sets the instructions you want Claude to do very frequently, such as:

Bash commands you want to run frequently
Files it should really know about when making changes or big architectural decisions
MCP servers
This file is great for sharing across your team so you set it once and everyone has the same extended functionality.

# Flow Project AI Assistant Configuration

## Project Overview

This is a Flow blockchain application with Cadence smart contracts and FCL frontend integration.

## Team-wide Development Standards

- MCP servers standardized across development environments
- Git workflow and commit message standards enforced
- Follow official Flow documentation patterns
- Use incremental, checkpoint-based development
- Test on emulator before testnet deployment
- Implement proper resource handling with @ and & syntax
- Follow MetadataViews standards for NFT projects

## Frequently Used Commands

- `flow emulator start` - Start local development environment
- `flow project deploy --network emulator` - Deploy contracts locally
- `flow transactions send ./cadence/transactions/example.cdc --network emulator` - Execute transactions locally
- `npm run dev` - Start frontend development server

## Key Files to Reference

- flow.json - Project configuration and contract deployments
- cadence/contracts/ - Smart contract implementations
- frontend/src/config.js - FCL configuration and contract addresses

## MCP Servers

- Use flow-mcp for reading blockchain data, managing accounts, checking balances, and interacting with native contracts.
- Use flow-defi-mcp fro checking token prices, swapping tokens on decentralized exchanges, and interacting with ERC20 tokens.

## Architecture Notes

[Document your specific project architecture, contract relationships, and deployment strategies]

Workflow Strategies
Claude Code excels when following a structured development approach. We recommend you implement this four-stage methodology:

Stage 1: Idea Development
Objective: Bounce ideas with CC in order to have a better understanding of what can be built and why it would work.

Example Conversation:
User: "I want to create a collectible card game on Flow where players can battle and evolve their cards"

Claude Code Response: [Analyzes requirements, suggests NFT architecture, identifies game mechanics, proposes contract structure]


Outputs:

Detailed project requirements document
Technical architecture overview
Flow-specific implementation considerations
Resource and timeline estimates

Stage 2: Visualization
Objective: Create visual representations and demos to validate project concepts before development. You can use Claude Code during this process, but it is best to combine LLM models like Gemini 2.5 in order to create the visual representations.

Tools and Techniques:

Mermaid Diagrams: Generate contract relationship diagrams, user flow charts, and system architecture visuals
UI Mockups: Create interface mockups for frontend applications
Contract Schemas: Visualize data structures and resource relationships
Transaction Flow Maps: Diagram user interactions and blockchain state changes


User: "Create a diagram showing how card evolution works in my game"

[Claude Code generates Mermaid diagram showing contract interactions, resource transformations, and event emissions]


Stage 3: Planning with Claude Code
Objective: Break down the project into manageable, incremental development tasks using Claude Code's planning capabilities.

Planning Process:

Enable Planning Mode: Explicitly tell Claude Code you're in planning phase or cycle through the different modes (with Shift + Tab) until you reach Plan Mode
Confirm Knowledge Comprehension: Ask Claude to read important files first and then confirm the knowledge with you. Immediately ask it questions about the codebase to verify its knowledge
Plan Generation: Tell CC to generate an action plan that is incremental and has specific goals and checkpoints (this file can be called T0-DO.md and placed in a /tasks folder that will contain relevant information regarding the completion of specific tasks or steps)
Task Breakdown: Request comprehensive task decomposition for incremental changes
Dependency Mapping: Identify task dependencies and critical path
Checkpoint Strategy: Define git commit points and testing milestones

User: "Set up a roadmap and plan of the to-do's that need to be completed for my card game NFT contracts"

Claude Code Response:
Task 1: Set up basic NFT contract structure
- Implement NonFungibleToken interface
- Add MetadataViews compatibility
- Create basic card resource
- Write deployment transaction
- Checkpoint: Basic NFT functionality

Task 2: Add game mechanics
- Implement battle system
- Add evolution functionality
- Create game state management
- Write game transaction scripts
- Checkpoint: Core game mechanics

[Continues with detailed breakdown]


Planning Outputs:

Generate a detailed to-do list that is thoroughly divided between goals, objectives, checkpoints and tasks that need to be achieved in an incremental manner
Dependency graph showing task relationships
Testing strategy for each development phase
Deployment sequence and validation protocols
A downside of using CC is that it does not have a checkpoint control like the agent chat does in Cursor. So making frequent git commits and working on separate branches can help you mitigate this. Never attempt to give Claude Code a big task as it will most liekly not have enough knowledge about the task at hand to be able to complete it successfully.

Stage 4: Build Execution
Objective: Implement planned tasks systematically using Claude Code's development capabilities.

Build Process:

Task Assignment: Work on one incremental task at a time
Implementation: Use Claude Code to generate code, debug issues, and optimize solutions.
Reporting: After completing a task, CC should generate a report of what it did and why it has done it in a md file in the /tasks folder so that you can have a better understanding of the changes made
Validation: Test each component thoroughly before proceeding
Documentation: Generate inline documentation and update project docs
Checkpoint: Commit working code with descriptive messages
Updating: Ask Claude Code to update the TO-DO.md with the completed steps and changes once the commit has been approved.
Development Workflow:
User: "Implement Task 1: Basic NFT contract structure"

[Claude Code generates contract code, deployment scripts, and tests]

User: "Test this implementation"

[Claude Code provides testing commands and validation scripts]

User: "Commit this checkpoint"

[Claude Code suggests commit message and validates completion]


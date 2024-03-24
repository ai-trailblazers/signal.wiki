## 1. Introduction
This document outlines the architecture and pseudocode for the Signal project, focusing on integrating AI-driven automations into Slack and Jira using Python and LangChain. The goal is to ensure all team members are aligned with the system's design and implementation strategy.

## 2. System Architecture
### 2.1 High-Level Architecture
The system comprises the following key modules:
- **Slack Integration Module**: Handles communication and interactions with Slack.
- **Jira Integration Module**: Manages interactions with Jira for project updates and ticket management.
- **AI Engine**: Utilizes LangChain and OpenAI to provide intelligent automation and responses.
- **Agent**: Coordinates between different modules, ensuring smooth data flow and processing.

#### 2.1.1 Architectural Diagram
![signal_system_architecture](https://github.com/ai-trailblazers/signal/assets/31381226/47b8a273-9d31-46b4-9713-af22aaf05484)

### 2.2 Module Descriptions
#### 2.2.1 Slack Integration Module
**Responsibilities**:
- Receive and send messages to/from Slack.
- Pass messages to the Core Engine.
- Confirm sending of project status with the user before sending a message to the boss.

#### 2.2.2 Jira Integration Module
**Responsibilities**:
- Search Jira for a specific project owned by a specific user (based on config).
- Retrieve project details ([exact details TBD](https://github.com/ai-trailblazers/signal/issues/10)).


#### RAG Integration Module
- Retrieve sample project status updates to mimic user's voice

#### 2.2.3 Core Engine
**Responsibilities**:
- Filter messages from unmonitored users based on config.
- Manage error handling and module dependencies.

#### 2.2.4 AI Agent
**Responsibilities**:
- Identifying boss status requests via Slack tool
- Pulling current project statuses via Jira took
- Retrieving sample project status updates from RAG pipeline
- Sending status updates to the boss via Slack tool


## 3. Pseudocode
### 3.1 Slack Integration Module
```
class SlackIntegration:
    def __init__(self, ai_engine):
        self.ai_engine = ai_engine

    def listen_for_messages(self):
        # Code to listen for incoming messages from Slack
        pass

    def process_message(self, message):
        # Code to process the message
        # Determine if it needs to consult the AI engine
        pass

    def send_message(self, message):
        # Code to send a message to Slack
        pass
```
### 3.2 Jira Integration Module
```
class JiraIntegration:
    def __init__(self, ai_engine):
        self.ai_engine = ai_engine

    def update_ticket(self, ticket_id, updates):
        # Code to update a Jira ticket
        pass

    def retrieve_ticket_info(self, ticket_id):
        # Code to retrieve information about a Jira ticket
        pass
```
### 3.3 AI Engine
```
class AIEngine:
    def process_query(self, query):
        # Code to process the query using LangChain and OpenAI
        pass
```
### 3.4 Orchestrator
```
class Orchestrator:
    def __init__(self, slack_integration, jira_integration):
        self.slack_integration = slack_integration
        self.jira_integration = jira_integration

    def orchestrate(self):
        # Code to manage the flow between modules
        pass
```

## JSON Configuration Details
- Boss' account name in Slack
- Project sample source files
- Slack Bot ID
- Jira Instance ID / Url / something
- VectorDB details
- OpenAI keys

## 4. Conclusion
The documented architecture and pseudocode provide a foundational understanding of the Signal project's system design. Each team member is encouraged to review these documents thoroughly to ensure alignment and clarity on the project's direction and implementation strategy. Moving forward, the team will collaboratively refine these documents and commit to the proposed architecture and coding approach.
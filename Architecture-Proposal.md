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
    def __init__(self, core_engine):
        self.core_engine = core_engine

    def listen_for_messages(self):
        # Code to listen for incoming messages from Slack
        pass

    def process_message(self, message):
        # Code to process the message and determine if it needs to consult the Core Engine
        pass

    def send_confirmation(self, message):
        # Code to send a confirmation message to the user before sending critical updates
        pass
```
### 3.2 Jira Integration Module
```
class JiraIntegration:
    def __init__(self, core_engine):
        self.core_engine = core_engine

    def search_project(self, user_id, project_id):
        # Code to search for a specific project owned by a specific user
        pass

    def retrieve_project_details(self, project_id):
        # Code to retrieve details about a specific project
        pass
```
### 3.3 RAG Integration Module
```
class RAGIntegration:
    def __init__(self, core_engine):
        self.core_engine = core_engine

    def retrieve_sample_updates(self):
        # Code to retrieve sample project status updates to mimic user's voice
        pass
```
### 3.4 Core Engine
```
class CoreEngine:
    def __init__(self, slack_integration, jira_integration, rag_integration):
        self.slack_integration = slack_integration
        self.jira_integration = jira_integration
        self.rag_integration = rag_integration

    def filter_messages(self, message):
        # Code to filter messages from unmonitored users
        pass

    def handle_errors(self):
        # Code to manage error handling across modules
        pass
```
### 3.5 AI Engine
class AIAgent:
    def __init__(self, core_engine):
        self.core_engine = core_engine

    def identify_boss_requests(self, message):
        # Code to identify boss status requests via Slack tool
        pass

    def pull_project_statuses(self):
        # Code to pull current project statuses via Jira tool
        pass

    def send_status_updates(self, message):
        # Code to send status updates to the boss via Slack tool
        pass

## JSON Configuration Details
- Boss' account name in Slack
- Project sample source files
- Slack Bot ID
- Jira Instance ID / Url / something
- VectorDB details
- OpenAI keys

## 4. Conclusion
The documented architecture and pseudocode provide a foundational understanding of the Signal project's system design. Each team member is encouraged to review these documents thoroughly to ensure alignment and clarity on the project's direction and implementation strategy. Moving forward, the team will collaboratively refine these documents and commit to the proposed architecture and coding approach.
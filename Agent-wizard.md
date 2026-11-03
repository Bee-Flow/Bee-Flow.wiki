# Agent wizard

A guided way to create an agent: you describe it in your own words and the AI builds the first version, which you then refine by chatting. The result is a regular agent that opens in the [Agent Designer](Agent-designer).

URL: `/app/agent-wizard`. It is the same Agent Studio as the Designer, opened in wizard mode. From the Agents overview, **New agent** → **Create with AI** opens it too; the sidebar entry is **Create agent with AI**. You need the permission to manage agents.

## Steps

### 1. Describe the agent

The landing page is titled **Create a new agent**. Type what the agent should do (for example "Build an agent that answers questions in Slack and other chats based on the documentation I provide"), pick the model tier with the selector next to the send button, and send. Enter sends, Shift+Enter adds a line.

Under **Or start from a template** are three starting points that fill in the prompt for you:

| Template | Purpose |
|----------|---------|
| Teamchat Q&A | Answer questions in team chat using your documentation. |
| Morning Planner | Plan the day from your calendar, tasks and open threads. |
| Bug Triage | Score incoming bugs, set priorities and log them in the team tracker. |

**Create empty agent** skips the AI and opens the editor on an empty agent.

### 2. Refine with AI

The wizard saves a placeholder agent (named **Untitled agent**) and opens the editor with a chat panel, **Refine this agent with AI**. Your first prompt is sent there at once. The assistant fills in the name, description, avatar, instructions, model and apps. Ask it for more ("Make the tone more friendly", "Add a step to summarise the result at the end"); after each change it lists what it touched, with **Undo** for the newest change only.

### 3. Adjust and publish

Next to the chat you have the full editor: the **Role** tab, **Can use** (knowledge, skills, tools), **Test** and **Used by**, the model, apps, files and **Advanced settings**. Everything is described in the [Agent Designer](Agent-designer). The agent is saved as you go (**Saving…**, **Saved**). **Publish** chooses who can use it: **Personal**, **Entire Organisation** or specific groups.

If the plan limit of the organisation blocks a save, a banner **Plan limit reached** links to the licence settings.

## When to use which

| Use the wizard | Use the designer |
|----------------|--------------------|
| First-time creator | Power user with specific needs |
| You want a "good enough" agent fast | You are tuning instructions and tool selection precisely |
| You do not know which apps and tools to enable | You know exactly which actions to allow |
| You want to describe the goal and refine by chat | You want to inspect and override every field |

Both produce the same kind of agent, and you can switch at any time (**Manual editor**).

# Microsoft Power Platform Engineer Kata

## Brief

**Scenario: "Internal Project Tracker"**

Your company needs a simple app to help teams track internal projects and related tasks.

You've been asked to create a working prototype that allows users to:

- Create and view projects
- Add and manage tasks related to those projects
- Automatically notify the project owner when all tasks for a project are marked complete

You have 60 minutes to demonstrate your approach. It doesn't have to be perfect — focus on building the core logic and explain your thinking as you go.

---

## Preparation

The practical exercise asks candidates to use **Copilot Studio for Power Apps** live on the call to build the solution (or an alternative such as Claude via MCP).

Candidates should prepare by having an agentic AI and Power Apps environment ready for the interview. If you haven't used this before, we recommend practicing before taking the test.

### Useful Resources

- [AI Overview for Canvas Apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/ai-overview)
- [How to Use MCP with Power Platform](https://learn.microsoft.com/en-us/power-platform/developer/howto/use-mcp?tabs=macos)
- [Dataverse MCP](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp)

---

## Requirements

### Data Model (Dataverse)

Create two tables:

#### Project

| Field  | Type                                      |
|--------|-------------------------------------------|
| Name   | Text                                      |
| Owner  | User lookup                               |
| Status | Choice: Not Started, Active, Completed    |

#### Task

| Field   | Type                                |
|---------|-------------------------------------|
| Title   | Text                                |
| Project | Lookup to Project                   |
| Status  | Choice: To Do, In Progress, Done    |

### App

Build either a **Canvas App** or **Model-driven App** (your choice).

The app should allow:

- Viewing all projects
- Adding new projects
- Viewing and editing related tasks
- Marking tasks as done

### Automation (Power Automate)

When all tasks for a project are marked "Done," send an email notification to the Project Owner and update the Project's Status to "Completed."

---

## Explain Your Thinking

While building, describe what you're doing and why.

You can use any approach within the Power Platform you're comfortable with.

# Timeline Management Tool

I built this timeline tool to manage projects for a team of about 20 people. It connects to Jira to make Agile/Scrum project management easier: see every project on one Gantt chart, manage User Stories on a drag-and-drop board, and push changes to Jira.

**Project page:** https://phuong961.github.io/timeline-showcase/

**How I work with AI agents:** https://phuong961.github.io/timeline-showcase/how-i-work.html

![Opening a project from the Gantt chart, then dragging a User Story to In Progress](assets/demo.gif)

## How it works

```mermaid
flowchart LR
  PM([PO / PM]) --> UI[Web interface<br/>plain JavaScript]
  UI <-->|JSON API| S[server.py<br/>Python]
  S <--> DB[(db.json)]
  S -->|subtasks, statuses, dates| J[Jira]
  S <-->|reads docs, suggests stories| C[Claude CLI]
  S -->|deadline reminders| T[Telegram]
```

| In Timeline Tool | In Jira |
| --- | --- |
| Add a Task to a Story that has a Jira link | A new subtask is created and its link is saved back to the Task |
| Move a Task / Issue / Story to another status | The linked Task / Issue / Story changes status, using your mapping |
| Update the information (status, start date, due date) | The information on Jira matches |

Sync runs one way, from the tool to Jira.

## Built with

Python standard library, plain JavaScript, and a single JSON file for storage. No packages to install and no build step.

This repo contains only the project pages. The tool's source code is private. Images and videos use sample data; Jira and the AI replies were simulated for recording.

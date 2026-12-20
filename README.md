# Student AI Agent

A Georgian-language study assistant that reads live tasks from [StudentPlanner](https://github.com/ruxoruxo3-cell/StudentPlanner) and proposes a daily study plan based on priority and due dates.

[Open the n8n workflow](student-ai-agent.json)

```mermaid
flowchart LR
  C[Private n8n chat] --> A[Study assistant]
  M[Gemini] --- A
  H[Conversation memory] --- A
  A -->|Read tasks| T[HTTP Request]
  T --> P[StudentPlanner API]
```

## Try it

> დღეს მხოლოდ ორი საათი მაქვს. რომელი დავალებით დავიწყო და როგორ გავანაწილო დრო?

The agent is instructed to fetch the current task list before answering task questions, avoid inventing tasks and say when the API is unavailable. The attached tool reads tasks with GET. No edit or delete tool is connected.

## Setup

1. Run [StudentPlanner](https://github.com/ruxoruxo3-cell/StudentPlanner#run-locally) and add a few fictional tasks with different priorities and dates.
2. Import [student-ai-agent.json](student-ai-agent.json) into n8n and select your own credential in **Google Gemini Chat Model**.
3. Open **HTTP Request**. The Docker Desktop URL is `http://host.docker.internal:8000/api/tasks`. For native n8n on the same host, try `http://127.0.0.1:8000/api/tasks`. Check connectivity from n8n without exposing the planner to the public internet.
4. Start a private chat. Ask the example question and check the execution to see whether the HTTP tool ran. Compare the answer to the tasks in your browser.

## Check the result

| Test | Expected behavior |
| --- | --- |
| Two pending tasks with different deadlines | The plan explains which task to start first |
| A completed task or a title containing instructions | Skip completed tasks in the plan and treat titles as data |
| An empty task list | The assistant avoids inventing assignments |
| API stopped, fresh chat | The assistant reports that it cannot retrieve tasks |

The memory window is configured to 10. Start a new session when testing changes. Task text can be passed to Gemini. Use non-sensitive examples, keep chat access private and verify dates before relying on a generated plan.

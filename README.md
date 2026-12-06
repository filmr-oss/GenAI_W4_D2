# Week 4 Day 2: LinkedIn Post Approval Workflow

I type a topic into a form. A **Writer Agent** drafts a LinkedIn post, a **Reviewer Agent** improves it, and it's emailed to me with **Approve / Reject** buttons. Only approved posts are saved to my Google Sheet.

## Workflow
```
Form (Topic) → Writer Agent → Reviewer Agent → Gmail (send and wait) → IF approved?
                                                                       ├─ yes → Google Sheet
                                                                       └─ no  → stop
```

| Node | What it does |
|---|---|
| Topic Form | n8n form with one required field: Topic |
| Writer Agent | Drafts a 120 to 180 word post |
| Reviewer Agent | Edits the draft: grammar, hook, length |
| Email for Approval | Gmail "send and wait": the run pauses until I click a button |
| Approved? | IF node checks which button I clicked |
| Save to Sheet | Adds Date, Topic, Final Post, Status |

## Google Sheet columns
**Date | Topic | Final Post | Status**

## How to use it
1. Import `LinkedIn_Post_Approval.json` in n8n.
2. Add your OpenAI key in both model nodes, connect Gmail, and type your email address.
3. In **Save to Sheet**, paste your sheet URL (make the 4 column headers first).
4. Activate it, open the form URL from the **Topic Form** node, and type a topic.
5. Check your inbox and click **Approve**.

## What I learned
Two agents with separate jobs give better results than one prompt doing everything.
"Send and wait" lets a human stay in control: nothing is saved until I approve it.

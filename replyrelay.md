# ReplyRelay

I built a CRM for two workspaces. Each team needed to track several people at the same company, remember what they’d promised and know when someone had asked them to stop reaching out.

## Who gets the lead?

Sales teams upload spreadsheets with different column names. I built the importer so a teammate can map each column to a CRM field before assigning leads.

Suppose an import contains ten rows, including two duplicates. Splitting the file first could give two people the same contact. The importer skips the duplicates first, then divides the eight remaining leads evenly between two teammates.

## What should the assistant remember?

I built a Model Context Protocol server with 12 tools for tasks such as looking up a lead, saving research, drafting a message and logging a reply.

When a long conversation won’t fit in the model’s context, I give priority to recent replies and pricing commitments. A teammate reviewing the draft needs to know what the team already promised. A person decides what to send.

## What keeps the workspaces separate?

PostgreSQL row level security controls which records each workspace can access. I also scoped relationships to the workspace, made writes safe to retry and added integration tests for database and CRM workflows.

This is a walkthrough of private client work. The import example uses illustrative numbers.

[Back to my profile](https://github.com/M-HARiS-2003)

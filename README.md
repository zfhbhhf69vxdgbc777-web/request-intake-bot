# request-intake-bot# Request Intake Bot (Training Version v1)
![Workflow](workflow.png)
A Telegram bot built with n8n and the OpenAI API that receives work requests
for a creative team, checks them, asks for missing details, and sends complete
requests to the right team.

> This is a learning project (v1), not a production system.

## What it does
1. A client sends a request on Telegram (video, design, copywriting, editing, photography).
2. A router (AI) decides if the message is a new request, a reply with details, a meeting request, or a question.
3. An AI step extracts the request type, campaign name, and deadline.
4. Code verifies that every extracted value actually appears in the message.
5. The request is checked against a requirements sheet (required fields per request type).
6. If details are missing, the bot asks for them. If complete, the request is logged, the right team is emailed, and the client gets a confirmation.
7. Anything the bot cannot parse is sent to human review. Failures send an alert to the owner (error workflow).

## Stack
n8n, OpenAI API, Telegram, Google Sheets, Gmail, Cal.com.

## What I learned
- AI can extract data, but code must verify it.
- A router that guesses between "new request" and "reply" needs clear rules and real examples from failures.
- Stateful conversations (pending requests) need careful design.

## Tested manually
Greeting, how-it-works question, meeting request, incomplete request followed by a reply, and a complete request sent to the team. Not tested at scale.

## Known limitations
- After a request is completed, a status question may still be answered as if details are missing (pending-request state is not always closed).
- No duplicate-message check.
- Team lookup depends on a sheet; a request type without a team gets a fallback reply only.
- Request status is not updated by the teams, so the bot cannot report progress.
- Not tested on a large set of messages.

## Next steps
Clean pending-request handling, duplicate detection, a test set with measured results, and a real database instead of Google Sheets.

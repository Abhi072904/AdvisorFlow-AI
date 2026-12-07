# AdvisorFlow AI

Public project copy for CMPSC 431W (Database Management Systems). This is separate from the course’s Classroom50 repository.

AdvisorFlow is an academic advising prototype. Students can compare course plans and ask for help. Advisors can review the evidence behind a recommendation and approve an outreach draft before anything is sent.

## What it does

- **Course planning:** Checks prerequisite order, term availability, and credit limits. In the fictional demo, three courses had to be taken in order, so the earliest modeled finish was Fall 2027 rather than Spring 2027.
- **Student requests:** Students can send an in-app request and see when their assigned advisor reviews it.
- **Evidence and outreach:** Advisors can check the source behind a finding and edit or approve a draft. Approval does not send the message.
- **Optional voice:** The app supports OpenAI Realtime or LiveKit. The scripted demo works without a microphone or API keys.

## Run it locally

Extract [the source package](AdvisorFlow-Final-Submission.zip). In the folder with `package.json`, run:

```bash
npm install
npm run accounts:demo
npm run dev
```

Use Node.js 22.16 or newer, then open <http://localhost:3000>. For a quick walkthrough, choose the student or advisor preview. The sample records are fictional, and the app does not connect to university records or replace an official degree audit.

[Repository setup guide](AdvisorFlow-GitHub-Upload.md) · [License](LICENSE)

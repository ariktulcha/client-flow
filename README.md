# 🤝 Client Flow

New client? One message, full setup. 30 seconds instead of 30 minutes.

Automated client onboarding and project lifecycle management for freelancers, agencies, and SMBs. Zero dedicated client onboarding skills existed on ClawHub before this.

## Install

```bash
clawhub install ariktulcha/client-flow
```

## What happens when you say "New client: Acme Corp"

```
"New client: Acme Corp, contact sarah@acme.com, website redesign, $15k, deadline March 30"
```

The skill executes in sequence:

```
1. 📁 Creates project folder structure (Drive/Dropbox)
      Acme Corp/
      ├── 01-Brief/project-brief.md  ← auto-generated
      ├── 02-Contracts/
      ├── 03-Design/
      ├── 04-Development/
      ├── 05-Content/
      ├── 06-Deliverables/
      └── 07-Communications/meeting-notes/

2. 📝 Generates project brief from your input

3. 📧 Sends welcome email to sarah@acme.com

4. 📅 Schedules kickoff meeting on Google Calendar

5. ✅ Creates task board in Todoist/ClickUp/Linear/Asana/Notion

6. 🔔 Sets up follow-up reminders (weekly check-ins, milestones, deadline)

7. 📋 Updates master client registry
```

## Beyond onboarding

```
"How are my projects doing?"     → status dashboard across all clients
"Draft an update for Acme Corp"  → progress email from project data
"Close the Beta LLC project"     → archive, thank-you email, testimonial follow-up
```

### Project status dashboard
```
🤝 Active Projects

1. Acme Corp — Website Redesign
   Status: On track ✅
   Next milestone: First mockup review (Feb 22)
   Outstanding: 3 of 8 tasks completed

2. Beta LLC — Brand Identity
   Status: Needs attention ⚠️
   Blocker: Waiting for client feedback since Feb 10
```

## Supported tools

| Function | Tools |
|----------|-------|
| File storage | Google Drive, Dropbox, local filesystem |
| Calendar | Google Calendar, Outlook |
| Tasks | Todoist, ClickUp, Linear, Asana, Notion, GitHub Issues |
| Email | Gmail, Outlook (or manual copy) |
| Notes | Notion |

## Customizable

- Project type templates (website, branding, consulting, development)
- Custom folder structures and task lists
- Email templates with your signature
- Multi-timezone kickoff scheduling
- Repeat client detection — adds new project to existing folder

## Part of the ClawHub Skills Collection

| Skill | What it does |
|-------|-------------|
| [daily-briefing-hub](https://github.com/ariktulcha/daily-briefing-hub) | Morning briefing across all your tools |
| [devops-bridge](https://github.com/ariktulcha/devops-bridge) | GitHub + CI + Slack + issue tracker bridge |
| [content-engine](https://github.com/ariktulcha/content-engine) | Research → draft → SEO → publish → promote |
| [biz-reporter](https://github.com/ariktulcha/biz-reporter) | Automated business reports from GA4, Stripe, social |
| **client-flow** | Client onboarding & project lifecycle |

## License

MIT

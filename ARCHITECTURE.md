# How the bots fit together

```mermaid
flowchart LR
    feeds([Public CVE feeds]) --> threat
    stack([Tech stack CSV]) --> threat
    logs([Okta and AWS log exports]) --> evidence
    chat([Incident channel in Slack]) --> ir
    email([Family email]) --> mom

    threat[Threat Bot<br/>what to patch] -. a person decides .-> evidence[Evidence Bot<br/>did anyone get in]
    evidence -. a person decides .-> ir[IR Paperwork Bot<br/>write it down]
    mom[Mom Ops Bot<br/>family calendar]

    puppets{{Master of Puppets}} -. watches .-> threat
    puppets -. watches .-> evidence
    puppets -. watches .-> ir
    puppets -. watches .-> mom
    puppets --> out([Datadog and Slack])
```

**The dotted lines between bots are people.** The bots don't talk to each other or start each other. A responder reads what one says and decides whether to use the next. That's slower than wiring them together, and it means one wrong bot can't set off the rest.

## What each one connects to

This is every outside service that gets data, and what it gets.

| Bot | Sends data to | What it sends | Keys it holds |
|---|---|---|---|
| **Threat Bot** | Slack | The alert, and a CISO brief when someone asks for one | Slack, and GitHub if you use it |
| | OSV | Package names and versions | |
| | EPSS | CVE numbers | |
| | Anthropic (off by default) | Top findings, including client names | Anthropic |
| **Evidence Bot** | Nobody | Nothing. It downloads public lists of bad addresses and compares them locally | None |
| **IR Paperwork Bot** | Slack | Status reports, reminders and links | Slack |
| | Jira and Confluence | Incident notes, decisions and the post-mortem | Atlassian |
| | An AI provider you choose (off by default) | Incident notes, with common secrets removed | That provider |
| **Mom Ops Bot** | Anthropic | The text of each email it processes | Anthropic |
| | Telegram | Alerts and approval requests | Telegram |
| | Cardly (optional) | Names, addresses and messages for birthday cards | Cardly |
| **Master of Puppets** | Datadog | Every finding, and who did what about it | Datadog |
| | Slack | High and Critical findings only | Slack |
| | OSV | Names and versions of the packages the bots use | |

Threat Bot can also read package lists from GitHub, with a read-only token if the repos are private. It reads CISA KEV and the official CVE list too, and sends them nothing about you.

## Where a person decides

| Bot | It can do by itself | It needs a person to |
|---|---|---|
| **Threat Bot** | Post the alert | Approve a fix, schedule it, or send the brief |
| **Evidence Bot** | Read logs and write a report | Decide what happened, and whether it's a breach |
| **IR Paperwork Bot** | Keep the ticket current and draft reports | Share a report, accept a risk, or close the incident |
| **Mom Ops Bot** | Add to the calendar and send reminders | Send email to anyone new, or spend money |
| **Master of Puppets** | Raise an alert | Stop a bot, start one, close a finding, or approve new code |

## Where they run

| Bot | Today | Watched by Master of Puppets |
|---|---|---|
| Threat Bot | Docker or Windows | On Windows only, for now |
| Evidence Bot | Docker, Windows, Mac or Linux. In Docker, it has no network | When its cases folder is on the same PC |
| IR Paperwork Bot | Docker, Windows, Mac or Linux | On Windows only, for now |
| Mom Ops Bot | Google Apps Script | From its audit sheet, downloaded by hand |
| Master of Puppets | Windows | Itself, plus a Datadog alert if it goes quiet |

GitHub builds and tests the three containers on every change. None of them has been deployed to a server yet.

## When something breaks

- **A check didn't run:** the report says so. Nothing is called clear just because a source was down.
- **An alert didn't post:** in Docker, Threat Bot shows as unhealthy. On Windows, Master of Puppets raises an alert.
- **Jira is down:** IR Paperwork Bot keeps the notes and tries again.
- **Datadog or Slack is down:** Master of Puppets retries on its next check.
- **A bot misbehaves:** a person stops it from Slack. Starting it again takes the passcode at the PC, so a stolen Slack account can stop a bot but never start one.

## What's next

1. Move Master of Puppets into a container, watching first and stopping bots later. To stop them, it would need control of Docker, and no bot gets that much power until there's a safe limit on it.
2. Move keys out of `.env` files and into a secrets manager.
3. Test Evidence Bot on public logs from real attacks, not only made-up ones.

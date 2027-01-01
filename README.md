<img src="banner.svg" alt="Security bots on a short leash. One large robot holds the strings of four smaller ones." width="100%">

I've led over 500 incidents. I used to lie on the floor between incident calls, so now I build security bots for people who could use some floor time.

Security teams are getting hit hard, and nobody in the middle of it has a free afternoon to automate the boring parts. I do. So I'm building them out here, where anyone can use them. I had a lot of fun making these.

## The bots

| | What it does | Known for |
|---|---|---|
| **[Threat Bot](https://github.com/KellyCodex/threat-intel-bot)** | Matches your tech stack to new vulnerabilities and posts what to fix first in Slack | Bad news, every weekday, 7:30 AM |
| **[Evidence Bot](https://github.com/KellyCodex/evidence-bot)** | Turns Okta and AWS logs into one timeline and a one-page finding | Knowing exactly where you were at 2:13 AM |
| **[IR Paperwork Bot](https://github.com/KellyCodex/ir-paperwork-bot)** | Runs the incident channel, updates Jira and drafts the post-mortem | Suffering so you don't have to |
| **[Mom Ops Bot](https://github.com/KellyCodex/mom-ops-bot)** | Turns school and family email into calendar events and reminders | Never being ambushed by picture day |
| 🎸 **[Master of Puppets](https://github.com/KellyCodex/master-of-puppets)** | Watches the other four for stolen keys, changed code and bad behavior | Trusting no one, including itself |

**How they work together:** Threat Bot says what to patch. Evidence Bot checks whether anyone got in. IR Paperwork Bot writes it all down. Master of Puppets holds the strings. **[See the architecture, and where your data goes.](ARCHITECTURE.md)**

## House rules

1. **A human makes the big calls.** Bots recommend. People decide.
2. **"I don't know" is a complete sentence.** If a check didn't run, the report says so. Nobody gets a fake all-clear.
3. **Everything leaves a trail.** Evidence is fingerprinted, approvals have names on them, and logs get checked for edits.
4. **The AI stays in its cage.** It can write a draft or pull out a date. It can't click, send or spend.
5. **Talk like a person.** If an executive needs a glossary, I'm not done writing.

## How I build them

Claude writes most of the code. I tell it what to build, what the bot isn't allowed to touch, and when it's wrong, which is a lot. I've been the tired person on the incident call, so I build bots that give you one clear recommendation instead of 40 more alerts. You still make the call.

## What I work with

**Know it well:** incident response, DFIR, SIEM, alerting, Slack, Jira, and explaining bad news to people in nice shoes

**Getting better every week:** Python, GitHub, detection engineering

These are working prototypes. Each security bot's README says what it can't do, because that's the part you actually need to know.

## Contact

<table>
<tr>
<td width="280"><img src="https://user-images.githubusercontent.com/103770244/166720458-ebe54efe-afee-44d3-be8c-f4053b6bc8dc.gif" alt="Two Dr. Stone characters whispering to each other" width="260"></td>
<td>
<b>Me, to the only other security person in the meeting.</b>
<br><br>
If your team is getting hammered, take a bot. If you want help, an extra brain, or someone who gets it, say hi.
<br><br>
<a href="mailto:k3llycodex@gmail.com">Email me</a><br>
<a href="https://www.linkedin.com/in/kellyheger/">LinkedIn</a>
</td>
</tr>
</table>

<sub>No responders were harmed in the making of these bots. Several were allowed to sleep. Powered by Extra spearmint gum and Paramore.</sub>

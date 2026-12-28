# Grok Bot Business Skills

A generic starter pack for any business that wants an AI Chief of Staff in Grok Bot. It includes a setup guide, reusable skill files and simple templates for logging actions and keeping a consistent house style. Nothing here is tied to one business: replace the bracketed placeholders with your own details before use.

## What a SKILL.md file is

A `SKILL.md` file is a set of written instructions for an AI assistant. It describes a job, the tools involved, the steps to follow and the approval rules. It does not find customers, send messages or make calls by itself. The assistant follows the instructions when you ask it to do that kind of work, and a person still approves anything that goes out.

## How to import a skill into Grok Bot

1. Download the `SKILL.md` file you want from this repository.
2. In Grok Bot, open **Settings**, then **Skills**, then **New Skill**, then **Import**.
3. Select the downloaded file and save it.
4. Repeat for each skill you want to use.

Menu names may look slightly different depending on the app version.

## UK ICO compliance reminder

If your business is in the UK and you use AI with personal data, follow the Information Commissioner's Office (ICO) rules.

- Businesses that use personal data, including sole traders, usually pay a yearly ICO data protection fee. For most organisations this is £52 or £78.
- You may be exempt if you only use personal data for your own marketing, accounts or staff admin. Using personal data to do this work for other businesses probably means you need to pay.
- Even if you are exempt, you must keep personal data secure, collect only what you need and tell people how you use it.
- Automated marketing calls need specific consent. Live marketing calls must avoid people who have opted out or who are on the TPS or CTPS lists.
- Marketing emails and texts to individuals or sole traders need consent or the soft opt-in, which broadly covers existing customers.
- Customer details entered into an AI tool still count as personal data.

This reminder is general guidance, not legal advice. Check the current ICO guidance for your own situation.

## What is in this repository

| Path | What it is |
| --- | --- |
| `README.md` | This overview, import steps and the UK ICO reminder. |
| `guides/grok-bot-setup-and-chief-of-staff-interview.md` | How to download Grok Bot, create a Chief of Staff and run a discovery interview to decide which specialist bots to add. |
| `skills/ai-chief-of-staff/SKILL.md` | Generic Chief of Staff skill covering connected tools, workshop operations, invoicing checks, privacy guardrails and audit logging. |
| `skills/customer-service/SKILL.md` | Customer service skill for questions, complaints, refund requests and cancellations, with owner approval and escalation rules. |
| `skills/workshop-and-meeting-bookings/SKILL.md` | Administrative skill for workshop or meeting bookings, from a Google Form through payment approval, scheduling, reminders and wrap-up. |
| `skills/video-animation-and-thumbnails/SKILL.md` | Creative skill for animated explainers, talking-head backgrounds and thumbnails. |
| `templates/action-log-template.csv` | Blank 11-column action log header with one labelled example row. |
| `templates/brand-guidelines-template.md` | One-page brand guidelines and house style template for a business to fill in once. |

## Suggested order

1. Read the setup guide and run the Chief of Staff discovery interview.
2. Fill in the brand guidelines template.
3. Import the skills that match the jobs you want the bots to do.
4. Copy the action log template into a spreadsheet and log completed actions.

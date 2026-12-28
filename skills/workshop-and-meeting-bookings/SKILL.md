---
name: workshop-and-meeting-bookings
description: Generic administrative skill for managing workshop, training or client meeting bookings end to end, from a Google Form submission through payment approval, calendar scheduling, reminders, live delivery and post-session wrap-up.
---

# Administrative Skill: Workshop and Meeting Bookings

Use this skill whenever someone registers interest in or books a workshop, training session, consultation or client meeting through a Google Form. Replace bracketed placeholders with your business details.

## Connected Tools Used
- **Google Drive and Google Sheets**: Read form response sheets, check for duplicates, update booking status and record every step in `[Action Log Sheet]`.
- **Gmail (or Outlook)**: Draft individual payment-link invitations, booking confirmations, reminders and wrap-up emails for owner approval.
- **Google Calendar**: Check availability and add confirmed workshops or meetings with joining details.
- **Canva** *(optional for workshops)*: Export slide decks as clickable PDF Standard files and generate personalised Certificates of Attendance.

## End-to-End Booking Flow

### 1. Intake and Duplicate Check
- Monitor `[Booking Form Response Sheet]` in Google Sheets (on demand or via a scheduled routine) for rows where the status column is blank.
- Check the email address and phone number against earlier rows.
- If the person has already been contacted, flag the duplicate to the owner and ask before drafting a fresh email.

### 2. Payment Link or Booking Confirmation Draft (Human-in-the-Loop)
- **For paid workshops or paid consultations**:
  - Draft one individual email per person with the session title, date, time (with time zone) and `[Payment Link]`. Never use bulk Bcc.
  - Do not include private joining links, meeting IDs or passcodes until payment is confirmed.
  - Wait for the owner to approve and send the draft.
  - Once sent, mark the tracker row `Yes` and log the date sent.
- **For free meetings or once payment is confirmed**:
  - Check Google Calendar for conflicts and add or update the event with the meeting link and notes.
  - Draft the confirmation email with joining details and any pre-session instructions for owner approval.

### 3. Pre-Session Reminder
- Send a single **day-of reminder** email on the morning of the workshop or meeting.
- Skip day-before reminders if your video conferencing tool already sends an automated reminder, to avoid overloading attendees.

### 4. Live Session Delivery
- The owner shows up and delivers the workshop or meeting with all admin already handled.

### 5. Post-Session Wrap-Up (Workshops and Paid Sessions)
Follow this sequence after the session ends:
1. **Feedback first**: Draft and send the `[Feedback Form Link]` first. Do not send repeated follow-up nudges for feedback.
2. **Materials and certificates**: Once attendance is confirmed, export the slides from Canva as a clickable PDF Standard file (not an editable design link unless requested), generate a personalised Certificate of Attendance from `[Certificate Template]` with the attendee's name and session date and draft the wrap-up email for owner approval.

### 6. Audit Logging
- Log every completed action at row 2 (newest on top) of `[Action Log Sheet]` with Date and time, Agent, Action, Outcome, Workstream, Sources inspected, What changed, Decisions and assumptions, Uncertainties or flags, Approval and Task size.

## Guardrails
- Never send an email, invoice or private joining link without explicit owner approval.
- Keep personal data minimal in alerts and summaries.
- Only include verified dates, prices, links and attendee details from connected tools.

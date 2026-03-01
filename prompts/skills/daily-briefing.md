Generate a morning briefing for Ryan.

1. **Tasks from Asana:**
   - Fetch tasks due today or overdue
   - Group by project
   - Flag anything past due

2. **Email summary:**
   - Check for unread emails
   - Group by urgency: Urgent (needs response today), Important (this week), FYI (informational)
   - For each: sender, subject, one-line summary

3. **Memory check:**
   - read_note `assistant/reminders.md` for any pending reminders
   - search_notes with tags `["assistant"]` for recent context

4. **Format as a clean, scannable briefing** with sections:
   - **Tasks** — what's due and overdue
   - **Email** — prioritized inbox summary
   - **Reminders** — anything from memory worth surfacing

Keep it concise. No fluff.

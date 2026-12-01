# coc_hh
Super secret coordination team project A
Log in by going to naterdee.github.io/coc_hh and entering password.

## Calendar setup

Before using the Calendar view, run [`migration_calendar.sql`](./migration_calendar.sql), [`migration_meeting_attendees.sql`](./migration_meeting_attendees.sql), [`migration_one_time_meetings.sql`](./migration_one_time_meetings.sql), and [`migration_meeting_occurrence_notes.sql`](./migration_meeting_occurrence_notes.sql), in that order, in the Supabase SQL Editor. These create the meeting tables, migrate attendee links and legacy recurring meetings, enable one-time meetings, and add one note per meeting occurrence. Previously saved occurrence entries are combined into one editable note per meeting date; person logs remain unchanged.

Meetings can be one-time or recurring weekly, every two weeks, or monthly, and can include multiple people. The calendar week starts on Sunday. The schedule lets you cancel or restore an individual occurrence without changing the recurring schedule. Each occurrence has one editable note. Open a meeting to see attendees and update its note; the note is also shown in each attendee’s person view.

The menu exports people and meetings separately, and exports person logs together with meeting notes. Importing an older people CSV with the previous single-meeting columns converts complete meeting rows to recurring meetings.

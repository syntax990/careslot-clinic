# CareSlot Clinic

A clinic appointment booking prototype.

**Live demo:** https://claude.ai/artifact/6Jaaw7kbo2cYrw5eZhURho

## Features
- Patients pick a day and a time slot and book with name, phone and notes
- No double booking: a slot is locked while it is being claimed, then checked before saving
- Staff queue showing all upcoming bookings, updated live, with a "Mark done" button
- AI summary of each patient's notes (short bullets plus an urgency line, no diagnosis)
- Mobile-first layout with dark mode

## Tech
- Single-file HTML, CSS and JavaScript
- Shared database and AI summary provided by the Claude artifact runtime

## Notes
- Prototype only: there is no staff login yet
- Runs fully only on the live demo link above, because the database and AI calls come from the Claude runtime

## Planned
- Spring Boot + MySQL backend with a unique constraint on (doctor_id, slot_time)
- React frontend
- Staff authentication and cancellations

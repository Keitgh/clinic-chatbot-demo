# Kate: AI agents for aesthetic clinics (demo)

A clickable demo of AI agents running an aesthetic clinic's workflows, not a chatbot. Patients talk to one AI concierge, Kate. Behind her, four agents (Concierge, Booking, Patient care and Operations) do the work, and people approve what matters.

**Live demo:** https://keitgh.github.io/clinic-chatbot-demo/

## What it shows
- **The same 11:30 pm WhatsApp message answered two ways:** a traditional chatbot's reply next to the AI agent's, plus what the agents do behind the scenes.
- **How Kate is organised:** channels, Kate as the orchestrator, the four agents, the clinic's systems and the people in charge. The agent at work lights up as the demo plays.
- **Three live panes:** the shared inbox, the agents' work log (each step with the system used and why), and the clinic's numbers for the week.

## The eight workflows
1. **Late-night enquiry:** a pigmentation enquiry before a wedding becomes a paid consultation, with the CRM updated, a reminder set and a summary for the doctor.
2. **Photos for the doctor:** an image quality check, a retake, the photo filed, and a medical question passed to the doctor.
3. **Missed call, cancellation:** a missed call followed up on WhatsApp, the visit moved, and the empty slot refilled from the waiting list.
4. **Aftercare escalation:** a recovery check-in finds warning signs, and the nurse is alerted at once (995 for emergencies).
5. **Packages and reviews:** personalised reminders for overdue reviews and unused package sessions, sent only with consent and after approval.
6. **Stock from bookings:** consumables forecast from booked procedures, expiry warnings, and a restock request for approval.
7. **Consult notes to sign:** a digital health form, a recording made with consent, and draft notes the doctor checks and signs.
8. **Insights and alerts:** an early warning about no-shows, the last 30 days' numbers (conversion, ad cost per new patient, appointment use, revenue by branch, productivity, retention), and the owner's morning brief.

Pick any workflow, or press **Play all 8**. You'll be asked to approve things along the way, as the nurse, the manager or the doctor. Type a clinic's name at the top to personalise the demo.

## Notes
- The clinic, prices, people and figures are made up.
- Everything is scripted. Nothing connects to WhatsApp, a calendar, a payment provider or patient records.
- Kate never diagnoses or gives medical advice. Clinical questions go to doctors and nurses.
- It's a single `index.html` file with no build step.

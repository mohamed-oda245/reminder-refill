# Reminder refill

A small interactive page that plays a clinic's day: the reminder that goes out the evening before, the
one that goes out two hours before, and the refill when a patient cancels and the slot is offered to the
next person in the same hour.

**Live:** https://mohamed-oda245.github.io/reminder-refill/

Press "Run the day" and it walks through the day on its own, or step it yourself. The message log on the
right is what the patient would receive, and "Tomorrow's list" is what the front desk starts with.

## What it does not do

- It sends nothing. Every message appears in the page's own log; no WhatsApp, no SMS, no email.
- The patients, names and times are invented for the demo.
- There are no automated tests. It is one HTML file, and the only check is running the day and reading
  the log.
- It is not connected to a calendar or a booking system; the slots are part of the demo data.

A demo by the5vs.

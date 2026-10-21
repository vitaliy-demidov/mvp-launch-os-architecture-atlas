# 00. Operational Logic

## Product

Salon Launch OS is a booking and client operating system for a service business.

## Users

- Client: books a service, chooses time, receives reminders, returns for repeat visits.
- Salon owner: sees revenue, schedule load, services, staff utilization, no-shows.
- Master: sees daily schedule, client notes, service details, booking status.
- Admin: manages services, prices, schedule, cancellations, payments, and notifications.

## Main Problem

Bookings live in chat, phone calls, personal notes, and spreadsheets. This creates double bookings, forgotten reminders, no-show losses, unclear staff load, and weak repeat-visit management.

## Main Scenario

1. Client opens booking link.
2. Client chooses service, master, date, and slot.
3. System validates slot availability.
4. Client confirms booking and optionally pays a deposit.
5. Master sees the booking in schedule.
6. Client receives reminder before visit.
7. Visit is completed, cancelled, or marked no-show.
8. System creates repeat-visit prompt or follow-up message.

## Success Metric

North star metric: completed bookings per week.

Guardrails:

- no double bookings;
- reminder delivery rate above 95%;
- owner can understand schedule load in under 30 seconds;
- master can see daily schedule without asking admin.

## MVP Boundary

MVP includes booking, schedule, clients, services, staff, reminders, statuses, admin dashboard, and basic analytics.

MVP does not include marketplace discovery, loyalty program, complex payroll, advanced CRM automation, multi-location franchise logic, or native mobile apps.

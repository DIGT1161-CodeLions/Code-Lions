# Risks and Constraints Document for BinDay

## Context

BinDay helps residents track garbage, recycling, and organic waste pickups through a mobile-friendly web application. Residents enter their collection schedules, review upcoming pickups, and export reminders to an existing calendar application.

## Content

### Project Risks

#### Schedule Accuracy

- **Incorrect starting date**: A resident can select the correct weekday but the wrong week for a biweekly pickup. Show the next few pickup dates before the resident saves the schedule.
- **Holiday and service changes**: A manually configured schedule can become outdated when a municipality moves a pickup. Make schedules easy to edit and tell residents to check their municipality’s calendar for exceptions.

#### Calendar Export and Reminders

- **Outdated calendar entries**: If a resident imports a calendar file and later edits the schedule in BinDay, the imported reminders may still show the original dates. Explain how to replace old entries when exporting an updated schedule.
- **Missed alerts**: An event may appear on the correct date without triggering a reminder if the calendar app ignores the exported alert or device notifications are disabled. Test the export with supported calendar apps and explain how residents can verify an alert after import.

#### Usability and Accessibility

- **Confusion between waste types**: Residents may misread a pickup list if garbage, recycling, and organic waste are distinguished only by colour. Include a text label for each waste type wherever pickups appear.
- **Mobile entry errors**: Small controls or truncated dates can make it easy to select the wrong pickup day. Test the schedule form on narrow screens and show the full weekday and date in the confirmation.

### Project Constraints

- **Manual configuration**: Residents must be able to set up and maintain schedules using their local collection information. The core workflow must work without a municipal data feed.
- **Calendar-based reminders**: BinDay must support exporting reminders to an existing calendar application. After import, alert delivery depends on the calendar application and device settings.
- **Mobile accessibility**: Schedule entry, pickup review, and calendar export must be usable on small screens and with a keyboard or screen reader.
- **Simplicity and maintainability**: Keep external dependencies to a minimum and use the same pickup-date calculation for the upcoming list and calendar export so both stay consistent.

## Decisions (if any)

- The MVP uses resident-entered schedules and calendar export.
- Supported recurrence patterns, handling of one-time pickup changes, and target calendar applications remain open.

## Next Steps

- [ ] Confirm which recurrence patterns and one-time schedule changes the MVP will support (owner: TBD, due date: TBD).
- [ ] Verify that the pickup list and calendar export show matching dates for weekly and biweekly schedules across a year boundary (owner: TBD, due date: TBD).
- [ ] Select target calendar applications and test reminder import, alert timing, and re-export after a schedule edit (owner: TBD, due date: TBD).
- [ ] Test schedule entry, pickup review, and export on a small screen, with a keyboard, and with a screen reader (owner: TBD, due date: TBD).
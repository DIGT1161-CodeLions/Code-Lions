# User Stories & Acceptance Criteria

## Context

BinDay is a mobile-friendly web application
designed to help residents keep track of their garbage, recycling,
and organic waste collection schedules. The primary users are
residents who have difficulty remembering collection dates or which
bins to put out. This section outlines the main user stories and
the acceptance criteria that will be used to determine whether
each feature works as intended.

## Content

### Epic

Help residents stay informed about upcoming garbage collection
days through accurate collection schedules and timely reminders.

### User Story 1: Add a Collection Schedule

As a resident, I want to enter my collection schedule so that
I can keep track of upcoming pickup dates.

**Acceptance Criteria:**

- Given I am on the Add Schedule screen, when I select a
  collection type, start date, and repeat frequency and save
  the schedule, then it appears in my collection plan.
- Given I have not entered all the required information,
  when I attempt to save the schedule, then the application
  displays a validation message.
- Given I have saved a recurring collection schedule,
  when upcoming dates are generated, then they follow
  the selected repeat frequency.

### User Story 2: View Upcoming Collection Dates

As a resident, I want to view upcoming collection dates
so that I can plan ahead.

**Acceptance Criteria:**

- Given I have saved a collection schedule, when I open
  the Upcoming Pickups screen, then I can view my upcoming
  collection dates.
- Given I have multiple collection dates, when I view
  upcoming pickups, then the dates are displayed in
  chronological order.
- Given I have not added any collection schedules, when
  I open the Upcoming Pickups screen, then I am informed
  that no schedules have been added.

### User Story 3: Identify Collection Types

As a resident, I want to see which bins are collected on
a specific day so that I know which bins to put out.

**Acceptance Criteria:**

- Given I have saved collection schedules, when I view
  an upcoming pickup date, then the corresponding
  collection type is clearly displayed.
- Given multiple collection types are scheduled for the
  same day, when I view that date, then all applicable
  collection types are displayed.
- Given I am viewing the collection schedule, when
  different collection types are displayed, then I can
  easily distinguish between garbage, recycling,
  and organic waste.

### User Story 4: Add a Calendar Reminder

As a resident, I want to receive a reminder before
collection day so that I do not forget to put my bins out.

**Acceptance Criteria:**

- Given I am viewing upcoming pickups, when I select
  a collection date and choose Add to Calendar, then
  I can review the event and reminder details.
- Given I select an evening-before reminder, when I
  export the calendar event, then the exported file
  includes a reminder for the previous evening.
- Given I export a collection event, when I import it
  into a compatible calendar application, then the
  correct collection date and collection type are displayed.

### Non-Functional Acceptance Criteria

- The application must be usable on both mobile and
  desktop devices.
- Collection schedules should load within 3 seconds
  under normal network conditions.
- Text, icons, and controls must be clear and easy to use.
- The application should support screen readers.
- Recurring collection dates must be calculated accurately.
- Users must not be required to provide their home address
  to create a collection schedule.

## Decisions

- The MVP will focus on manually entered collection
  schedules rather than automatic address-based lookup.
- Calendar event export will be used to support collection
  reminders.
- Garbage, recycling, and organic waste will be the
  primary collection types supported.
- Automatic municipal schedule retrieval and SMS
  notifications will be considered for future versions.

## Next Steps

- [ ] Review and finalize user stories
- [ ] Create wireframes based on the user stories
- [ ] Convert user stories into development tasks
- [ ] Create test cases based on the acceptance criteria

# Data Content Document for BinDay

## Context

This document outlines the data content requirements for BinDay, which aims to assist residents in tracking their garbage, recycling, and organic waste collection schedules effectively.

The data requirements are divided into two categories: the minimum viable product (MVP) and future development. The MVP uses a lightweight client-side architecture with browser localStorage, while future iterations may introduce user accounts, centralized storage, municipal data integration, and automated notification services.

## Content

### MVP Data Specifications

#### Collection Schedule Data

- **Schedule ID**: Unique identifier for each saved collection schedule.
- **Collection Type**: Type of waste (Garbage, Recycling, Organic).
- **Start Date**: The initial collection date selected by the user.
- **Frequency**: Weekly or biweekly collection.
- **Location**: Optional location label associated with the collection schedule.

#### Pickup Occurrence Data

- **Schedule ID**: Reference to the associated collection schedule.
- **Pickup Date**: Calculated date of the upcoming collection.
- **Collection Type**: Type of waste being collected.

Upcoming pickup occurrences are calculated dynamically from saved collection schedules rather than stored as separate records.

#### Calendar Event Data

- **Event Title**: Description of the scheduled waste collection.
- **Event Date**: Scheduled collection date.
- **Reminder Time**: Time at which the reminder should occur.
- **Event Description**: Additional information about the collection.

Calendar events are generated on demand and exported as calendar files (.ics). Reminder delivery is handled by the user's calendar application.

### MVP Data Relationships

- Each collection schedule can generate multiple recurring pickup occurrences.
- Multiple collection types can be scheduled for the same date.
- Each pickup occurrence is associated with an existing collection schedule.
- Each selected pickup occurrence can generate a calendar event.
- Collection schedules are stored locally without requiring a user account.

### MVP Data Flow

1. The user enters their collection type, start date, and collection frequency.
2. The application validates the entered information.
3. The collection schedule is saved in browser localStorage.
4. The application calculates upcoming collection dates based on the selected frequency.
5. Upcoming pickups are displayed on the Home and Upcoming Pickups screens.
6. The user can edit or remove saved collection schedules.
7. The user can export selected pickups to an external calendar application.
8. The calendar application manages and delivers collection reminders.

### MVP Data Security and Privacy

- Collection schedules are stored locally in the user's browser.
- Personal information such as names, email addresses, phone numbers, and residential addresses is not required.
- Users can manage and delete their saved collection schedules.
- No centralized database or interaction tracking is required.
- Saved collection schedules may be lost if the user clears their browser data.
- Fictional data will be used during development and testing.

## Future Data Requirements

The following data specifications represent potential extensions to BinDay beyond the MVP. These features may be introduced in later iterations if the application expands to include user accounts, centralized data storage, municipal data integration, and dedicated notification services.

### Future Data Specifications

#### User Information

- **User ID**: Unique identifier for each user (e.g., UUID).
- **Name**: Full name of the user.
- **Email**: User's email address for notifications.
- **Phone Number**: Optional contact number.
- **Address**: User's residential address to determine collection schedules.
- **User Preferences**:
  - Preferred notification method (SMS, Email, Push notifications).
  - Frequency of reminders (1 day before, 2 days before, etc.).

#### Collection Schedule Data

- **Location ID**: Unique identifier for each location associated with a collection schedule.
- **Collection Type**: Type of waste (Garbage, Recycling, Organic).
- **Pickup Days**: Array of days of the week when collection occurs (e.g., ["Monday", "Thursday"]).
- **Collection Time**: The time frame in which collection occurs (e.g., "6:00 AM - 8:00 AM").
- **Holidays**: Array of public holidays that may affect collection schedules.
- **Schedule Adjustments**: Changes to collection dates resulting from holidays or service disruptions.

#### Notification Data

- **Notification ID**: Unique identifier for each notification sent.
- **User ID**: Reference to the user to whom the notification is sent.
- **Notification Type**: Type of notification (Reminder, Alert).
- **Date/Time Sent**: Timestamp for when the notification was sent.
- **Message Content**: The content of the notification message.
- **Status**: Status of the notification (Sent, Delivered, Failed).

#### Interaction Log

- **Log ID**: Unique identifier for each interaction record.
- **User ID**: Reference to the user interacting with the application.
- **Interaction Type**: Type of interaction (Scheduled pickup view, Reminder setup, etc.).
- **Timestamp**: Date and time of the interaction.
- **Device Used**: Device used for interaction (Mobile, Desktop).

### Future Data Relationships

- Each user can have multiple collection schedules based on their address and the collection types they wish to track.
- Each notification is linked to a specific user, ensuring personalized communication.
- Collection schedules can be associated with municipal locations and collection zones.
- Interaction logs may be associated with user accounts to improve user experience and evaluate application performance, subject to privacy requirements.

### Future Data Flow

1. The user registers and provides the necessary account information and address.
2. The user configures their preferred collection types and notification preferences.
3. The application retrieves collection data based on the user's address.
4. Collection schedules are updated to reflect municipal changes and holiday adjustments.
5. The application generates and sends notifications according to the user's schedule and preferences.
6. Relevant interactions and notification delivery information may be recorded for analysis and improvements, subject to user consent and applicable privacy requirements.

### Future Data Security and Privacy

- Personal user data must be securely stored and handled in accordance with applicable data protection regulations.
- Users will be given options to control their data, including account deletion and data export.
- Personal information will only be collected when necessary to support application functionality.
- Authentication and access controls will be implemented to protect user accounts.
- Analytics and interaction tracking will be subject to appropriate consent and privacy controls.

## Decisions

- The MVP will use browser localStorage for data persistence.
- Collection schedules will be entered manually by users.
- Upcoming pickup dates will be calculated dynamically based on the selected collection frequency.
- Calendar events will be exported to external calendar applications.
- User accounts and personal information are not required for the MVP.
- Municipal address lookup, automatic holiday adjustments, dedicated notification services, centralized storage, and analytics are deferred to future iterations.
- Future data specifications will be retained to support potential expansion of the application.

## Next Steps

### MVP Implementation

- [ ] Define TypeScript interfaces for collection schedules and pickup occurrences.
- [ ] Implement localStorage persistence for collection schedules.
- [ ] Implement weekly and biweekly collection date calculations.
- [ ] Implement schedule input validation, editing, and deletion.
- [ ] Implement calendar event generation and export.
- [ ] Validate data handling against user stories and acceptance criteria.
- [ ] Test schedule persistence and data accuracy.

### Future Development

- [ ] Review and confirm additional data fields and relationships.
- [ ] Evaluate municipal collection schedule data sources and update processes.
- [ ] Review automated notification requirements.
- [ ] Evaluate centralized storage and authentication requirements.
- [ ] Review privacy and data protection requirements before collecting personal information.

# Data Content Document for BinDay

## Context
This document outlines the data content requirements for BinDay, which aims to assist residents in tracking their garbage, recycling, and organic waste collection schedules effectively.

## Content

### Data Specifications

#### User Information
- **User ID**: Unique identifier for each user (e.g., UUID)
- **Name**: Full name of the user
- **Email**: User’s email address for notifications
- **Phone Number**: Optional contact number
- **Address**: User's residential address (to determine collection schedule)
- **User Preferences**:
  - Preferred notification method (SMS, Email, Push notifications)
  - Frequency of reminders (1 day before, 2 days before, etc.)

#### Collection Schedule Data
- **Location ID**: Unique identifier for each location associated with a collection schedule
- **Collection Type**: Type of waste (Garbage, Recycling, Organic)
- **Pickup Days**: Array of days of the week when collection occurs (e.g., ["Monday", "Thursday"])
- **Collection Time**: The time frame in which collection occurs (e.g., "6:00 AM - 8:00 AM")
- **Holidays**: Array of public holidays that may affect collection schedules (e.g., ["2023-12-25", "2023-01-01"])

#### Notification Data
- **Notification ID**: Unique identifier for each notification sent
- **User ID**: Reference to the user to whom the notification is sent
- **Notification Type**: Type of notification (Reminder, Alert)
- **Date/Time Sent**: Timestamp for when the notification was sent
- **Message Content**: The content of the notification message
- **Status**: Status of the notification (Sent, Delivered, Failed)

#### Interaction Log
- **Log ID**: Unique identifier for each interaction record
- **User ID**: Reference to the user interacting with the application
- **Interaction Type**: Type of interaction (Scheduled pickup view, Reminder setup, etc.)
- **Timestamp**: Date and time of the interaction
- **Device Used**: Device used for interaction (Mobile, Desktop)

### Data Relationships
- Each user can have multiple collection schedules based on their address and the collection types they wish to track.
- Each notification is linked to a specific user, ensuring personalized communication.
- Interaction logs are tied to user accounts to improve user experience and validate data efficacy.

### Data Flow
1. User registers and provides personal information and address.
2. User inputs their preferred collection schedule through the web application.
3. Application retrieves collection data based on the user's address.
4. User sets their notification preferences for reminders.
5. The application generates and sends notifications according to the user’s schedule.
6. All interactions and notifications are logged for future analysis and improvements.

### Data Security and Privacy
- Personal user data will be securely stored and handled in compliance with applicable data protection regulations (e.g., GDPR).
- Users will be given options to control their data, including account deletion and data export.

## Decisions (if any)
- No decisions recorded yet.

## Next Steps
- [ ] Review and confirm the data fields and relationships (owner: TBD, due date: TBD).
- [ ] Confirm the collection schedule data source and update process (owner: TBD, due date: TBD).
- [ ] Review notification requirements and privacy requirements (owner: TBD, due date: TBD).

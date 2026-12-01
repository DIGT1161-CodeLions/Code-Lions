# Architecture & Components

## Context

BinDay is a mobile-friendly web application designed to help residents manage their garbage, recycling, and organic waste collection schedules. The architecture prioritizes simplicity, accessibility, and maintainability while minimizing external dependencies for the MVP.

The application allows users to manually configure collection schedules, view upcoming pickups, and export collection reminders to their existing calendar application.

## Content

### Technology Stack

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface |
| TypeScript | Type safety and application logic |
| Vite | Development and build tooling |
| Tailwind CSS | Responsive styling |
| localStorage | Persistent collection schedule storage |
| Vercel | Application hosting |
| GitHub | Version control and team collaboration |

### System Architecture

BinDay will use a proposed client-side architecture for the MVP. Collection schedules will be processed and stored locally in the user's browser without requiring a dedicated backend or database.

Users will manually configure their collection schedules, with the option to associate them with a location if needed. Collection dates can be adjusted manually when holidays or other disruptions affect regular schedules.

Calendar reminders will be handled by the user's existing calendar application rather than a dedicated notification service.

```mermaid
flowchart TD
    A[User] --> B[React User Interface]
    B --> C[Schedule Management]
    C <--> D[Local Storage]
    C --> E[Pickup Date Calculation]
    E --> F[Upcoming Pickups]
    F --> G[Calendar Export]
    G --> H[User Calendar]
    B --> I[Schedule Adjustment]
    I --> C
```

### Application Components

| Component | Responsibility |
| --- | --- |
| Home | Display the next scheduled collection |
| Add Schedule | Accept collection type, starting date, frequency, and optional location |
| Upcoming Pickups | Display future collection dates chronologically |
| Schedule Manager | Validate, create, update, and remove collection schedules |
| Date Calculator | Calculate recurring weekly and biweekly collection dates |
| Schedule Adjustment | Allow users to manually adjust collection dates affected by holidays or other changes |
| Calendar Export | Generate calendar events with collection reminders |
| Navigation | Provide consistent navigation between screens |

### Data Flow

1. The user enters their collection schedule and optional location information.
2. The application validates and stores the schedule locally.
3. The date calculator determines upcoming collection dates.
4. The user can manually adjust collection dates when necessary.
5. The interface displays the next and upcoming pickups.
6. The user exports a selected pickup to their calendar.
7. The user's calendar application handles reminder delivery.

### Data Storage and Privacy

The MVP will use browser localStorage to retain collection schedules between sessions. This approach reduces implementation complexity and avoids the need for centralized storage of personal information.

Personal information such as names, email addresses, and phone numbers will not be required for the core functionality. Users should be able to modify or remove their stored collection schedules.

A limitation of local storage is that collection schedules may be lost if browser data is cleared and will not automatically synchronize across devices.

### Future Considerations

The following features may be considered in future iterations beyond the initial MVP:

- Municipal address lookup and automatic schedule retrieval.
- Automatic holiday schedule adjustments.
- User accounts and authentication.
- Push notifications, SMS, and email reminders.
- Notification delivery tracking.
- Cloud storage and synchronization across devices.
- Usage analytics and interaction logging.
- Progressive Web App support for a more native-like experience.

## Decisions

The following design decisions are proposed for the MVP:

- Use a mobile-friendly, component-based web architecture to support different screen sizes.
- Avoid municipal API dependencies to reduce external dependencies and development complexity.
- Use manual schedule entry and calendar integration to deliver the core functionality.
- Use browser localStorage instead of a dedicated backend database for the initial implementation.
- Delegate reminder delivery to the user's existing calendar application.
- Defer authentication, dedicated notification services, and analytics infrastructure until required by the project scope.

**Owner:** Code Lions development team

**Date:** November 30, 2026

## Next Steps

- [ ] Confirm the technology stack and architecture with the team.
- [ ] Define reusable interface components based on the existing prototypes.
- [ ] Finalize the collection schedule data structure.
- [ ] Implement and test recurring collection date calculations.
- [ ] Implement persistent schedule storage and manual schedule adjustments.
- [ ] Validate calendar export and reminder functionality.
- [ ] Test responsiveness and accessibility across mobile and desktop devices.

**Owners and due dates:** To be confirmed during the next team planning session.



\# Architecture \& Components



\## Context



BinDay is a mobile-friendly web application designed to help

residents manage their garbage, recycling, and organics

collection schedules. The architecture prioritizes simplicity,

accessibility, and maintainability while avoiding unnecessary

external dependencies for the MVP.



\## Content



\### Technology Stack



| Technology | Purpose |

| --- | --- |

| React | Component-based user interface |

| TypeScript | Type safety and application logic |

| Vite | Development and build tooling |

| Tailwind CSS | Responsive styling |

| localStorage | Persistent collection schedule storage |

| Vercel | Application hosting |

| GitHub | Version control and team collaboration |



\### System Architecture



BinDay will use a client-side architecture. Collection schedules

will be processed and stored locally in the user's browser,

without requiring a dedicated backend or database for the MVP.



```mermaid

flowchart TD

&#x20;   A\[User] --> B\[React User Interface]

&#x20;   B --> C\[Schedule Management]

&#x20;   C <--> D\[Local Storage]

&#x20;   C --> E\[Pickup Date Calculation]

&#x20;   E --> F\[Upcoming Pickups]

&#x20;   F --> G\[Calendar Export]

&#x20;   G --> H\[User Calendar]

```



\### Application Components



| Component | Responsibility |

| --- | --- |

| Home | Display the next scheduled collection |

| Add Schedule | Accept collection type, starting date, and frequency |

| Upcoming Pickups | Display future collection dates chronologically |

| Schedule Manager | Validate and manage collection schedules |

| Date Calculator | Calculate weekly and biweekly collection dates |

| Calendar Export | Generate calendar events with collection reminders |

| Navigation | Provide consistent navigation between screens |



\### Data Flow



1\. The user enters their collection schedule.

2\. The application validates and stores the schedule locally.

3\. The date calculator determines upcoming collection dates.

4\. The interface displays the next and upcoming pickups.

5\. The user can export a selected pickup to their calendar.



\### Future Considerations



\- Municipal address lookup and automatic schedule retrieval.

\- Push notifications and SMS reminders.

\- Cloud storage and synchronization across devices.

\- Progressive Web App support for a more native-like experience.



\## Decisions



\- Use a mobile-friendly, component-based web architecture

&#x20; to support different screen sizes.

\- Avoid municipal API dependencies for the initial MVP.

\- Use manual schedule entry and calendar integration to

&#x20; reduce development complexity.

\- Proposed: use browser localStorage instead of a dedicated

&#x20; backend database for the MVP.



Owner: Code Lions development team



Date: November 30, 2026 (proposed design record)



\## Next Steps



\- \[ ] Confirm the technology stack with the team.

\- \[ ] Define reusable interface components.

\- \[ ] Implement and test collection date calculations.

\- \[ ] Implement persistent schedule storage.

\- \[ ] Validate calendar export and reminder functionality.



Owners and due dates: To be confirmed by the team.




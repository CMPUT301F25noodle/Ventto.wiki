# CRC Cards - Team: Noodle

---

## Waitlist

| Responsibility | Collaborators |
|----------------|---------------|
| - Allows a user to join and leave for events<br>- List all user phones on an event Waitlist<br>- When user presses on an event, it pops up in Event dialog<br>- Provide count of entrants on waitlist<br>- Maintains waitlist as entrants drop<br>- Heir | - Event<br>- Entrant<br>- LotteryEngine<br>- Admin<br>- Organizer |

---

## Event

| Responsibility | Collaborators |
|----------------|---------------|
| - Maintain event details (Title, time, location organizer)<br>- Event status tracking<br>- Enforce registration window and waitlist<br>- Sends event-related criteria<br>- Track number of entrants<br>- Join multiple locations<br>- Confirm selected entrant<br>- Interests and availability<br>- Handle poster upload/update | - Admin<br>- GeoLocationService<br>- GeoLocationService<br>- Entrant<br>- Organizer<br>- Organizer<br>- FilterCriteria<br>- EventDataBase<br>- RegistrationWindow |

---

## EventDataBase

| Responsibility | Collaborators |
|----------------|---------------|
| - List all events, entrants, waitlist info<br>- Store QR codes, posters, and registration windows, log<br>- log data of scanned QR codes<br>- entrant history<br>- Provide queries for viewing entrant lists and counts | - Event<br>- Entrant<br>- Event<br>- QrCode<br>- Admin<br>- Organizer<br>- LotteryEngine<br>- RegistrationWindow<br>- FilterCriteria |

---

## RegistrationWindow

| Responsibility | Collaborators |
|----------------|---------------|
| - Define and validate registration start/end times<br>- Display timestamps on event pages<br>- Prevent signup outside active window | - Event<br>- EventDataBase<br>- Admin |

---

## Entrant

| Responsibility | Collaborators |
|----------------|---------------|
| - Join/Leave waitlist<br>- Accept/Decline event invitation<br>- Notify preferences<br>- Retry in lottery when invited entrant declines<br>- Scan QR code history and list<br>- Manage notification preferences<br>- Sign up via QR<br>- Authenticate device | - Event<br>- EventDataBase<br>- Notifier<br>- Organizer<br>- Admin<br>- QrCode<br>- Authentication<br>- GeoLocationService |

---

## FilterCriteria

| Responsibility | Collaborators |
|----------------|---------------|
| - Encapsulate filters (location-based, geolocation availability)<br>- Apply filters when listing or searching events<br>- Entrant interests come from profiles | - Event<br>- EventDataBase<br>- Admin |

---

## QrCode

| Responsibility | Collaborators |
|----------------|---------------|
| - Generate QR for each event<br>- Link QR to event details page<br>- Expire QR when event ends | - Event<br>- EventDataBase<br>- Entrant<br>- Organizer |

---

## Authentication

| Responsibility | Collaborators |
|----------------|---------------|
| - Authenticate entrant using device passkey<br>- Stay manual login using phone/email<br>- Register device credentials securely | - Entrant<br>- User<br>- Organizer |

---

## LotteryEngine

| Responsibility | Collaborators |
|----------------|---------------|
| - Play lottery draws<br>- Handle win/waitlist<br>- Select entrants based on criteria<br>- Select entrants size for selection<br>- Updates EventDataBase with lottery results | - Waitlist<br>- Event<br>- EventDataBase<br>- Entrant<br>- FilterCriteria<br>- Admin |

---

## Notifier

| Responsibility | Collaborators |
|----------------|---------------|
| - send win/lose notifications<br>- handle opt-out/opt-in preferences<br>- show toast notifications<br>- For admin view, log all notifications sent<br>- Send notifications to all in waiting list and entrants | - Entrant<br>- Event<br>- LotteryEngine<br>- Admin<br>- NotificationLog<br>- Waitlist |

---

## NotificationLog

| Responsibility | Collaborators |
|----------------|---------------|
| - Store all notifiers to entrants<br>- Allow admin to review logs<br>- Maintain timestamp<br>- Inform users in Notification Logs | - EventDataBase<br>- Notifier<br>- Admin<br>- Organizer |

---

## GeoLocationService

| Responsibility | Collaborators |
|----------------|---------------|
| - Manage location-based event<br>- Toggle geolocation on/off for event<br>- Verify entrant location for eligibility | - Event<br>- Entrant<br>- Admin |

---

## User

| Responsibility | Collaborators |
|----------------|---------------|
| - Create/update personal profile/image, phone num.<br>- Join events, leave, cancel<br>- Join events, manage preferences<br>- View event details<br>- Receive/view waitlist<br>- View overall participation history across events<br>- sends user-level notifications | - UserDatabase<br>- Entrant<br>- Event<br>- Authentication<br>- Notifier |

---

## UserDatabase

| Responsibility | Collaborators |
|----------------|---------------|
| - Store user profiles<br>- Manage authentication and linked accounts<br>- Sync entrant history and participation data | - Entrant<br>- User<br>- Admin<br>- Organizer<br>- Authentication |

---

## Organizer

| Responsibility | Collaborators |
|----------------|---------------|
| - Create/update/events User profile/profile, manage)<br>- Join events, manage profiles<br>- Update/upload and sync event posters to database<br>- Manage organizer event data in database<br>- Send notifications to all selected/on waitlist/cancelled entrants | - Event<br>- EventDataBase<br>- Event<br>- UserDatabase<br>- Profile<br>- Admin<br>- Notifier<br>- Entrant<br>- Waitlist<br>- Authentication |

---

## Admin

| Responsibility | Collaborators |
|----------------|---------------|
| - Create and manage events<br>- Browse and update user and event information<br>- Set registration windows<br>- Upload/Update event posters<br>- Delete events, profiles<br>- Remove entrants from the same size<br>- View entrant lists<br>- Access notification logs from organizer<br>- Remove violated organizers | - Event<br>- EventDataBase<br>- EventDataBase<br>- LotteryEngine<br>- GeoLocationService<br>- PosterManager<br>- RegistrationWindow<br>- User<br>- Organizer<br>- Authentication<br>- NotificationLog<br>- Organizer |
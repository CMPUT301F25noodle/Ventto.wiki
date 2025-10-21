# CRC Cards - Team: Noodle

---

## Waitlist

| Responsibility | Collaborators |
|----------------|---------------|
| - Allows a user to join and leave for events<br>- List all user phones on an event Waitlist<br>- Heir<br>- Provide count of entrants on waitlist<br>- Maintains waitlist as entrants drop | - Event<br>- Entrant<br>- GeoLocationService<br>- Entrant |

---

## Event

| Responsibility | Collaborators |
|----------------|---------------|
| - Maintain event details (Title, time, location organizer)<br>- Event status tracking<br>- Enforce registration window and waitlist capacity<br>- Sends event-related criteria<br>- Track number of entrants<br>- Join multiple locations<br>- Confirm selected entrant<br>- Interests and availability<br>- Handle poster upload/update | - Admin<br>- GeoLocationService<br>- GeoLocationService<br>- Entrant<br>- PosterManager<br>- PosterManager<br>- FilterCriteria<br>- EventDataBase<br>- RegistrationWindow |

---

## EventDataBase

| Responsibility | Collaborators |
|----------------|---------------|
| - List all events, entrants, waitlist info<br>- Store QR codes, posters, and registration windows, log<br>- log data of scanned QR codes<br>- entrant history<br>- Provide queries for viewing entrant lists and counts | - Event<br>- Entrant<br>- Event<br>- Admin<br>- PosterManager<br>- LotteryEngine<br>- RegistrationWindow<br>- ProfileManager |

---

## Profile

| Responsibility | Collaborators |
|----------------|---------------|
| - Create/Update/Delete profile info (name, email, phone number)<br>- Link device identity<br>- Mandatory history<br>- Manage authentication details | - Entrant<br>- Notifier<br>- Authentication<br>- ProfileManager |

---

## Entrant

| Responsibility | Collaborators |
|----------------|---------------|
| - Join/Leave waitlist<br>- Accept/Decline event invitation<br>- Notify preferences<br>- Retry in lottery when invited entrant declines<br>- Scan QR code history and list<br>- Manage notification preferences<br>- Sign up via QR<br>- Authenticate device | - Event<br>- Waitlist<br>- Notifier<br>- Profile<br>- EventDataBase<br>- QrCode<br>- Authentication |

---

## FilterCriteria

| Responsibility | Collaborators |
|----------------|---------------|
| - Encapsulate filters (location-based, geolocation availability)<br>- Apply filters when listing or searching events<br>- Entrant interests come from profiles | - Event<br>- EventDataBase<br>- Event<br>- ProfileManager |

---

## QrCode

| Responsibility | Collaborators |
|----------------|---------------|
| - Generate QR for each event<br>- Link QR to event details page<br>- Expire QR when event ends | - Event<br>- EventDataBase<br>- Entrant<br>- ProfileManager |

---

## Admin

| Responsibility | Collaborators |
|----------------|---------------|
| - Create and manage events<br>- Browse all events, entrants<br>- Admin-level event functions<br>- Upload/Update event posters<br>- Delete events, profiles<br>- Remove entrants from the same size<br>- View entrant lists | - Event<br>- EventDataBase<br>- Event<br>- GeoLocationService<br>- PosterManager<br>- Entrant<br>- RegistrationWindow<br>- Profile<br>- ProfileManager<br>- FilterCriteria |

---

## LotteryEngine

| Responsibility | Collaborators |
|----------------|---------------|
| - Play lottery draws<br>- Handle lost/draw<br>- Generate waiting list<br>- Select entrants based on criteria<br>- Select entrants size for selection<br>- Updates EventDataBase with lottery results | - Waitlist<br>- Event<br>- EventDataBase<br>- Entrant<br>- FilterCriteria<br>- Admin |

---

## Notifier

| Responsibility | Collaborators |
|----------------|---------------|
| - send win/lose notifications<br>- Handle opt-out/opt-in preferences<br>- Process notifications<br>- For admin view, log all notifications sent | - Entrant<br>- Event<br>- LotteryEngine<br>- Admin<br>- NotificationLog |

---

## NotificationLog

| Responsibility | Collaborators |
|----------------|---------------|
| - Store all notifiers to entrants<br>- Allow admin to review logs<br>- Maintain timestamp | - EventDataBase<br>- Notifier<br>- Admin |

---

## GeoLocationService

| Responsibility | Collaborators |
|----------------|---------------|
| - Manage location-based event<br>- Toggle geolocation on/off for event<br>- Verify entrant location for eligibility | - Event<br>- Entrant<br>- Admin |

---

## RegistrationWindow

| Responsibility | Collaborators |
|----------------|---------------|
| - Define and validate registration start/end times<br>- Display timestamps on event page<br>- Prevent signup outside active window | - Event<br>- EventDataBase<br>- Admin |

---

## ProfileManager

| Responsibility | Collaborators |
|----------------|---------------|
| - Create/Update/Delete profiles<br>- Admin remove profiles<br>- Admin browse profiles<br>- Sync entrant data with database | - Admin<br>- Entrant<br>- Event<br>- EventDataBase |

---

## PosterManager

| Responsibility | Collaborators |
|----------------|---------------|
| - Upload/update and store event posters<br>- Validate and store data in database | - Event<br>- EventDataBase<br>- Admin |

---

## Authentication

| Responsibility | Collaborators |
|----------------|---------------|
| - Authenticate entrant using QTP or device passkey<br>- Stay manual login using phone/email<br>- Register device credentials securely | - Entrant<br>- Profile |
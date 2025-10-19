# Object-Oriented Analysis (CRC Cards)

---

### DBConnector

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle communication from the application to the database | — |
| Provide uniform interface for all data accesses | — |



### Authenticator

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle authentication of different roles | DBConnector |



### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Manage user info | Authenticator |
| Join or leave events | Event |
| Track event registration and selection history | DBConnector |
| Manage notification preferences | Notifier |
| Manage and update personal profile | Profile |
| Interact with event organizers | Organizer |



### Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and update events | Event |
| Set lottery and participation parameters | Lottery |
| View and manage event entrants | Entrant |
| Export entrant lists | DBConnector |
| Send notifications | Notifier |
| Authenticate as organizer | Authenticator |



### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events, profiles, images, and organizers | DBConnector |
| Browse events, profiles, and uploaded content | Event, Profile |
| Review organizer notification logs | Notifier |



### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage event details | DBConnector |
| Handle registration period and participation limits | Organizer |
| Maintain waiting list and entrant records | Entrant |
| Integrate with lottery draws | Lottery |
| Display event information (including posters, QR codes) | Organizer |



### Notifier

| Responsibilities | Collaborators |
|------------------|---------------|
| Send event and lottery notifications to users | Entrant, Organizer |
| Manage notification preferences and types | Entrant |
| Log and track all notification activities | Administrator |

### Notification
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a specific notification | Notifier |
| Stores notificaiton details | LogEntry |



### Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage personal details | DBConnector |
| Allow updates and deletions of user data | Entrant |
| Display registration and history info | Entrant |



### Lottery

| Responsibilities | Collaborators |
|------------------|---------------|
| Conduct event lotteries and select winners | Organizer |
| Manage waiting list replacements | Entrant |
| Notify winners and losers | Notifier |


### Waitlist

| Responsibilities | Collaborators |
|------------------|---------------|
| -                | -             |

### EventEntry
| Responsibilities | Collaborators |
|------------------|---------------|
| Relate a entrant and their information to a specific event | Event |

### Log
| Responsibilities | Collaborators |
|------------------|---------------|
| -                | -             |

### LogEntry
| Responsibilities | Collaborators |
|------------------|---------------|
| -                | -             |

### QRCodeScanner
| Responsibilities | Collaborators |
|------------------|---------------|
| Read QR codes and relate to an event                | Camera             |

### QRCodeMaker
| Responsibilities | Collaborators |
|------------------|---------------|
| Turn event info into a QR code                | -             |

### GeoLocation
| Responsibilities | Collaborators |
|------------------|---------------|
| Obtain the entrant's location                | -             |


### Anticipated Other Classes

- **UIController** – Manages activity transitions and user interface flow  
- **MapHandler** – Handles map display and geolocation functions  
- **QRScanner** – Scans and decodes event QR codes

# Object-Oriented Analysis (CRC Cards)

---

### DBConnector

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle communication from the application to the database | Entrant |
| Provide uniform interface for all data accesses | Authenticator |
|  | Organizer |
|  | Administrator |
|  | Event |
|  | Profile |

---

### Authenticator

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle authentication of different roles | DBConnector |
|  | Entrant |
|  | Organizer |

---

### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Manage user info | Authenticator |
| Join or leave events | Event |
| Track event registration and selection history | DBConnector |
| Manage notification preferences | Notifier |
| Manage and update personal profile | Profile |
| Interact with event organizers | Organizer |
| Participate in lotteries and waitlists | Lottery |
|  | Waitlist |

---

### Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and update events | Event |
| Set lottery and participation parameters | Lottery |
| View and manage event entrants | Entrant |
| Export entrant lists | DBConnector |
| Send notifications | Notifier |
| Authenticate as organizer | Authenticator |

---

### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events, profiles, images, and organizers | DBConnector |
| Browse events, profiles, and uploaded content | Event |
|  | Profile |
| Review organizer notification logs | Notifier |
|  | Log |

---

### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage event details | DBConnector |
| Handle registration period and participation limits | Organizer |
| Maintain waiting list and entrant records | Entrant |
| Integrate with lottery draws | Lottery |
| Display event information (including posters, QR codes) | QRCodeMaker |
|  | QRCodeScanner |
|  | Waitlist |

---

### Notifier

| Responsibilities | Collaborators |
|------------------|---------------|
| Send event and lottery notifications to users | Entrant |
| Manage notification preferences and types | Organizer |
| Log and track all notification activities | Administrator |
|  | Lottery |
|  | Log |
|  | Notification |

---

### Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a specific notification | Notifier |
| Stores notification details | LogEntry |

---

### Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage personal details | DBConnector |
| Allow updates and deletions of user data | Entrant |
| Display registration and history info | Administrator |

---

### Lottery

| Responsibilities | Collaborators |
|------------------|-

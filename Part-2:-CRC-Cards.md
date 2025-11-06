# Object-Oriented Analysis (CRC Cards)
* Updated Nov 6 2025

---

### DBConnector

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle communication from the application to the database | Entrant |
| Provide uniform interface for all data accesses | Notification |
| Add, remove, and modify stored data | Invitation |
|  | Administrator |
|  | Event |
|  | Logger |
|  | NotificationManager |
|  | |
|  |  |


---

### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Manage user info | Waitlist  |
| Join or leave events | Event |
| Track event registration and selection history | DBConnector |
| Manage notification preferences | NotificationManager |
| Manage and update personal profile | Profile |
| Interact with event organizers | Notification |
| Participate in lotteries and waitlists | Lottery |
| Accept or decline an invitation | Invitation |
|  | |

---

### Organizer
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and update events | Event |
| Set lottery and participation parameters | Lottery |
| View and manage event entrants | Entrant |
| View entrant lists | DBConnector |
| Send notifications | Notifier |
| Authenticate as organizer | Authenticator |
| Set geolocation control for event | Waitlist |
| Cancel entrants that did not sign up | Geolocation |
| View geolocation for entry | Administrator |
| Set max capacity for waitlist | Logger |
|  | Profile |
|  | EventList |
|  | InvitationHandler |


---

### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events, profiles, images, and organizers | DBConnector |
| Browse events, profiles, and uploaded content | Event |
| Review organizer notification logs | Profile |
| Access and manage log reports | Notifier |
|  | Logger |
|  | Organizer |
|  | Media |
|  | Authenticator |
|  | EventList |
|  | InvitationHandler |
 

---

### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage event details | DBConnector |
| Handle registration period and participation limits | Organizer |
| Maintain waiting list and entrant records | Entrant |
| Integrate with lottery draws | Lottery |
| Display event information (including posters, QR codes) | QRCodeMaker |
| Allow joining directly from detail page | QRCodeScanner |
| Provide mechanism to upload media  | Waitlist |
| Output final list of entrants (CSV) | Logger |
|  | |
|  | |


---

### NotificationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Send event and lottery notifications to users | Entrant |
| Manage notification preferences and types | Organizer |
| Log and track all notification activities | Administrator |
| Sent notifiations to specific targets | Log |
|  | InvitationHandler |
|  | Lottery |
|  | Notification |

---

### Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a specific notification | Notifier |
| Stores notification details | Log |

---


### Invitation
| Responsibilities | Collaborators |
|------------------|---------------|
| Represents a single invitation | Entrant |
| Be loggable | Log |
|  | InvitationHandler |
|  | Organizer |
|  | Administrator |

---

### Profile
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage personal details | DBConnector |
| Allow updates and deletions of user data | Entrant |
| Display registration and history info | Administrator |
|  | Organizer |

---

### Lottery

| Responsibilities | Collaborators |
|------------------|---------------|
| Conduct event lotteries and select winners | Organizer |
| Manage waiting list replacements | Entrant |
| Notify winners and losers | Notifier |
| Explain how the lottery works | Waitlist |
|  | Event |
---

### Waitlist

| Responsibilities | Collaborators |
|------------------|---------------|
| Manage entrants waiting for event openings | Entrant |
| Track number of entrants in list | Event |
| Track entrants geolocation | Lottery |
| Verify entrant geolocation requirement | Geolocation |
| Cap number of entrants that may join waiting list | Organizer |

---

### Logger

| Responsibilities | Collaborators |
|------------------|---------------|
| Record and manage system activities | Administrator |
| Record event enrollment activities | Notifier |
|  | LogEntry |
|  | Organizer |
|  | Event |
|  | Invitation |
|  | InvitiationHandler | 
|  | Notification|
|  | LogReport |

---

### LogEntry

| Responsibilities | Collaborators |
|------------------|---------------|
| Store details of individual logged events | Logger |
|  | LogReport |


---

### LogReport
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Provide access to a filterable list of log entries | Administrator |
|  | Logger |
|  | LogEntry |


---

### QRCodeScanner
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Read QR codes and relate to an event | Event |
|  | QRCodeMaker |
|  | Camera |

---

### QRCodeMaker

| Responsibilities | Collaborators |
|------------------|---------------|
| Turn event info into a QR code | Event |
|  | QRCodeScanner |

---

### GeoLocation
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Obtain the entrant's location | Entrant |
| Provide location info to organizers | Organizer |
|  | Waitlist |

---

### Media
* Does not exist at this time

| Responsibilities | Collaborators |
|------------------|---------------|
| Stores a media item such as an image | Organizer |
|  | Administrator |

---


### Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Store details of individual invitation | Logger |
| Record what event invitation is for | Event |
| Record who invitation is for | Entrant |
| Record who invitation is from | DBConnector |
| Record if invitation has been accepted |  |


---

### InvitationLogEntry

| Responsibilities | Collaborators |
|------------------|---------------|
| Store details of individual logged invitations| Logger |
|  | LogReport |

---

### NotificationLogEntry

| Responsibilities | Collaborators |
|------------------|---------------|
| Store details of individual logged notification| Logger |
|  | LogReport |

---

### NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Service class for interacting with notification manager | NotificationManager |
|  | Event |

---



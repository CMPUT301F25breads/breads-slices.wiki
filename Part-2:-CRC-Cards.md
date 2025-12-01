# Object-Oriented Analysis (CRC Cards)
* Updated Nov 27, 2025

## EntrantController

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch entrants by ID or device ID | FirebaseFirestore |
| Generate new entrant IDs | Entrant |
| Create entrants and sub-entrants | Profile |
| Write and update entrants in the database | EventController |
| Update entrant and propagate changes to events | AsyncBatchExecutor |
| Delete entrants and remove them from events and waitlists | Logger |
| Re-enroll entrants after failed deletions | EntrantCallback |
| Provide asynchronous results via callbacks | DBWriteCallback |
| Clear all entrants (testing) | EntrantEventCallback |
|  | NotificationManager |

---

## EventController

| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch events by ID, organizer, entrant, date, or search filters | FirebaseFirestore |
| Create, write, update, and delete events | Event |
| Generate new event IDs | EventInfo |
| Manage entrants: add, remove, update event lists | Entrant |
| Manage waitlists: add, remove, validate distance | Waitlist |
| Handle geolocation checks | Location |
| Notify entrants during operations | NotificationManager |
| Run lotteries, assign winners/losers, and update event | AsyncBatchExecutor |
| Verify deletion of events | Logger |
| Provide asynchronous results via callbacks | EventCallback / EventListCallback / EntrantListCallback / EntrantEventCallback / DBWriteCallback |
| Clear events for testing | Tasks |
|  | NotificationService |

---

## LocationManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Check whether location permissions are granted | Location  |
| Fetch user's current GPS location asynchronously | |
| Return constructed `Location` objects from coordinates | |
| Compute distance between two locations |  |
| Provide asynchronous results when fetching location | |
| Handle permission and service-related failures |  |

---

## Logger

| Responsibilities | Collaborators |
|------------------|---------------|
| Configure logging mode | FirebaseFirestore |
| Log generic actionse| LogEntry |
| Log entrant events (joined, left, updated) | LogType |
| Log event lifecycle events (created, updated, deleted) | DBWriteCallback |
| Log lottery execution and outcomes | LogListCallback |
| Log invitations (sent, accepted, declined) | NotificationManager   |
| Log notifications and waitlist modifications | EntrantController |
| Log generic system and error messages | EventController |
| Retrieve logs by type or by event | |
| Delete individual logs and clear all logs | |

---

## NotificationDialog

| Responsibilities | Collaborators |
|------------------|---------------|
| Display UI dialog for composing notifications | |
| Capture user input (title + message) with validation | |
| Provide callbacks for Send and Cancel actions | |
| Display success and failure toast messages | |
| Inflate custom XML layout for dialog | |
| Create and manage an AlertDialog instance | |


---

## NotificationManager


| Responsibilities | Collaborators |
|------------------|---------------|
| Create and send individual notifications | Notification |
| Create and send bulk notifications | Invitation / NotificationService |
| Create and send invitations for events | Logger |
| Manage Firestore read/write/update/delete | FirebaseFirestore |
| Maintain singleton instance | EventController |
| Handle testing mode | EntrantController |
| Log all notification-related actions | AsyncBatchExecutor |
| Accept or decline invitations | DBWriteCallback |
| Fetch notifications or invitations by ID, sender, recipient, or event | NotificationCallback |
| Write, update, and clear notifications | NotificationListCallback |
| bulk sends and invitation flows | WriteBatch |

---

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Send notifications to all entrants on an event’s waitlist | Event |
| Send notifications to all entrants registered in an event | Entrant |
| Send notifications to a manually selected list of entrants | NotificationManager |
| Validate event and entrant lists before sending | DBWriteCallback |

---

## QRCodeManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes for events | QREncoder |
| Decode QR code strings into event IDs | DebugLogger |
| Save QR code images to device storage  | DBWriteCallback |
| Sanitization and QR code metadata | |
| Unified QR string formatting for events | |

---

## AsyncBatchExecutor

| Responsibilities | Collaborators |
|------------------|---------------|
| Execute a list of asynchronous operations in parallel | DBWriteCallback |
| Track success/failure of each operation | EntrantController  |
| Combine outcomes into a single final callback | EventController  |
| Handle batch completion | NotificationManager  |

---

## Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage personal profile data | Profile |
| Maintain entrant unique ID and device ID | EntrantController |
| Support hierarchical relationships |  |
| Add or remove sub-entrants |  |
| Track organized events (future use) |  |
| Represent admin status |  |

---

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage event metadata (name, description, times, capacities) | EventInfo |
| Maintain event ID | Waitlist |
| Manage list of entrants registered for the event | Entrant |
| Add or remove entrants from the event | Location |
| Track entrant IDs for Firestore serialization | EventList |
| Manage waitlist and enforce waitlist capacity | NotificationService |
| Add or remove entrants from waitlist | |
| Track entrant join locations for optional geolocation features |  |

---

## EventInfo

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and manage event data (name, description, guidelines) | Location |
| Store and manage event address | EventController |
| Store and manage event date and registration window | Event |
| Manage participant capacity (max entrants, current entrants) |  |
| Manage waitlist capacity |  |
| Track organizer ID |  |
| Track entrant distance and geolocation settings |  |
 

---

## InstanceUtil

| Responsibilities | Collaborators |
|------------------|---------------|
| Provide access to device-specific identifiers | |
| Retrieve Android device ID | |
| device-ID–based user identification |  |


## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a single invitation | Notification |
| Store event ID  | NotificationManager |
| Track acceptance |  |
| Track declination |  |
| Store who the invitation is for | |


---

## LogEntry

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a single log entry | Logger |
| Store log message | |
| Store log ID |  |
| Store timestamp |  |
| Store event ID (optional) |  |
| Store entrant ID (optional) |  |
| Store extra data map |  |

---


## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a general notification | NotificationManager |
| Store title/body text | Invitation |
| Store notification ID |  |
| Store sender/recipient IDs |  |
| Track read/unread state |  |
| Store event ID (optional) |  |

---

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store basic entrant info (name, email, phone) | Entrant |
| Store notification preference | EntrantController |
| Store entrant ID |  |

---

## Waitlist


| Responsibilities | Collaborators |
|------------------|---------------|
| Store entrants in waitlist order | Entrant |
| Track entrant IDs | Event |
| Enforce max capacity | EventController |
| Add/remove entrants | Location |
| Track current size |  |
| Store join locations | |
| Look up entrants by ID |  |

---


## QREncoder

| Responsibilities | Collaborators |
|------------------|---------------|
| Encode a string into a QR bitmap | |
| Handle QR encoding errors |  |

---

## SearchSettings

| Responsibilities | Collaborators |
|------------------|---------------|
| Store search name and address | Location |
| Track search location | |
| Track availability window |  |
| Track selected entrant ID |  |
| Track enrollment toggle |  |

---
## ImageController

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload event images | Location |
| Delete event images | FireBase Firestore|
| Fetch image URL or full image lists | EventController |
| Clear all images | Image |
| | Event info |
| | Logger |
---
## Image

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an image that is uploaded | ImageController |
| Store in firebase | EventInfo |

---
## ProfileAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of entrants for admin view | Profile |
| Toggle between all entrants and organizer-only | ProfileController|
| Update list whenever there is profile deletion | DBWriteCallback |

---
## ProfileController

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all profiles from database | FireBase Firestore |
| Retrieve a single profile by ID | Profile|
| Determine whether profile is organizer or not |  |
| Deletes profiles from database by ID |  |
---


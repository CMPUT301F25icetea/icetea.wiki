# Event
## EventActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
| Display detail for each event| EventController
| A button that allows the  user to join the waitlist| EventEditActivity
| Display the result of the lottery | Event
## EventEditActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
| Edit event details| EventController
| Allow admin to upload poster| ImageUpload
| Display QR code | QRCodeReader
| | Event
## EventListActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
| Display event list for entrants| EventController
| | Event
## EventController
| Reponsibilities| Collaborators |
|----------------|---------------|
| Manage the list of events| EventDB
| Store the list of events into EventDB| Event
| Handle entrants leaving or joining| 
| Trigger lottery system|
| Communicate with the database| 
## QRCodeReader
| Reponsibilities| Collaborators |
|----------------|---------------|
| Generate or read QR Code | EventController
| | Event
## ImageUpload
| Reponsibilities| Collaborators |
|----------------|---------------|
| Upload images| EventController
| | Event
## EventDB
| Reponsibilities| Collaborators |
|----------------|---------------|
| Upload event to Firebase | EventDBConnector
| Read event from Firebase | Event
| Remove event from Firebase| 
## EventDBConnector
| Reponsibilities| Collaborators |
|----------------|---------------|
| Connects to the Firebase Firestore database| EventDB
## Event
| Reponsibilities| Collaborators |
|----------------|---------------|
| Keeps description of the event | 
| Keeps the date of the event |
| Keeps the location of the event |
| Keeps the capacity of the event | 
| Keeps the attendance list of the event| 

# LotterySystem
## LotteryController
| Reponsibilities| Collaborators |
|----------------|---------------|
| Generate the needed number of entrants from the pool| LotteryDB
| Notify the picked entrants|
| Update the attendance list| 

# Entrant
## EntrantAcitivity
| Reponsibilities| Collaborators |
|----------------|---------------|
| Display the entrant's name and detail | EntrantController
| | EntrantEditActivity
## EntrantEditActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
| Edit or update the entrant name| EntrantController
## EntrantController
| Reponsibilities| Collaborators |
|----------------|---------------|
| Store the entrants' data in EntrantDB | EntrantDB
| update the entrant's information in the database |
## EntrantDB
| Reponsibilities| Collaborators |
|----------------|---------------|
| Upload entrant to Firebase | EntrantDBConnector
| Read entrant from Firebase | Entrant
| Remove entrant from Firebase| 
## EntrantDBConnector
| Reponsibilities| Collaborators |
|----------------|---------------|
| Connects to the Firebase Firestone database | EntrantDB
## Entrant
| Reponsibilities| Collaborators |
|----------------|---------------|
| Keeps the entrant name |
| Keeps the entrant sex |
| Keeps the entrant age |

# Admin
## AdminActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
## AdminEditActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
## AdminController
| Reponsibilities| Collaborators |
|----------------|---------------|
## AdminDB
| Reponsibilities| Collaborators |
|----------------|---------------|
## AdmintDBConnector
| Reponsibilities| Collaborators |
|----------------|---------------|

# Organizer
## OrganizerActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
## OrganizerEditActivity
| Reponsibilities| Collaborators |
|----------------|---------------|
## OrganizerController
| Reponsibilities| Collaborators |
|----------------|---------------|
## OrganizerDB
| Reponsibilities| Collaborators |
|----------------|---------------|
## OrganizerDBConnector
| Reponsibilities| Collaborators |
|----------------|---------------|


# Event
## addEntrant
| Reponsibilities| Collaborators |
|----------------|---------------|
| Add the entrant to the lottery pool|
## removeEntrant
| Reponsibilities| Collaborators |
|----------------|---------------|
| Remove the entrant from the lottery pool|
## startLottery
| Reponsibilities| Collaborators |
|----------------|---------------|
| Start the lottery system when the registration is due| finalizeAttendence|
| Pass the result to finalizeAttendence| 
## openRegistration
| Reponsibilities| Collaborators |
|----------------|---------------|
| When the registration begins, allow the entrant to register| 
## closeRegistration
| Reponsibilities| Collaborators |
|----------------|---------------|
| When the registration closes, stop entrants from entering the pool| startLottery
| Trigger the lottery system|
## finalizeAttendence
| Reponsibilities| Collaborators |
|----------------|---------------|
| Store the finalized attendance when the lottery result is out| notifyEntrants
| Trigger the notifyEntrants| 
## notifyEntrants
| Reponsibilities| Collaborators |
|----------------|---------------|
| Notify the entrants when their name is picked and finalized|



| Reponsibilities| Collaborators |
|----------------|---------------|
| Keep details of information (even name, description, location, capacity, and more)| Lottry system
| Keep QR code detail | Notification system
| Allow entrants to join the event waitlist| Entrant
| When the registration is due, pick the final participant from the pool|
| Notify when the lottery is finalized|
# Entrant
| Reponsibilities| Collaborators |
|----------------|---------------|
# Organizer
| Reponsibilities| Collaborators |
|----------------|---------------|
# Lottery System
| Reponsibilities| Collaborators |
|----------------|---------------|
# Admin
| Reponsibilities| Collaborators |
|----------------|---------------|
# Notiflication
| Reponsibilities| Collaborators |
|----------------|---------------|
# Firebase
| Reponsibilities| Collaborators |
|----------------|---------------|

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

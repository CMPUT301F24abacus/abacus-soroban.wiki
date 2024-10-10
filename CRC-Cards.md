### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store information about an event. <br/> Keep track of entrants who are waiting for the draw of an event. <br/> Keep track of entrants chosen as attendees of an event. <br/> Randomly select entrants from the list of waiting entrants. | Facility <br/> User <br/> |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store information about a facility. | Event <br/> User <br/> |

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Store information about a user.<br/> Keeps track of user's status as an entrant, organizer and admin.<br/> For entrants: Keep list of entered events, and events being waited for. <br/> For organizers: Keep list of owned events and owned facilities.  | Event<br/> Facility<br/> |


### Media
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Handle event posters and profile images. <br/> Manage uploading, editing, and deleting images.<br/> | Event<br/> User<br/> |

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Generate QR code linked to event. <br/> Allows entrants to join the waiting list by scanning the QR code.<br/> | Event<br/> User<br/> |
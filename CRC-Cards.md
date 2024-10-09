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


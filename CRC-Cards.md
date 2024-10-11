### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications to users for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode <br/> EventFragment <br/> EventController  |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> FacilityFragment <br/> FacilityController|

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user.<br/> - Keep list of entered events, and events being waited for. <br/> - Keep list of owned facility and owned events. <br/> - Store profile picture of a user. <br/> Store images uploaded by a user. <br/> - Allows/denies user permissions depending on status as entrant, organizer or admin. <br/> - Store user settings (ex: opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/> ProfileFragment <br/> ManageProfileFragment <br/> UserController <br/>|

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Allows entrants to join the waiting list by scanning the QR code. <br/> - Store hash data of generated QR codes. <br/> - Allow entrants to join the event waiting list thru QR code scanning. | Event<br/> User<br/> |

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, pfp). <br/> - Handle user settings changes (opt in/out of notifications). <br/> - Handle deterministic profile image generation. | User<br/> ProfileFragment<br/> ManageProfileFragment<br/> |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle event creation, modification, and deletion. <br/> - Manage event participant selection and notifications? <br/> - Handle cancellation and replacement of entrants. | Event<br/> Facility<br/> User<br/> QRCode |

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to a facility. <br/> - Link facilities to events. | Facility<br/> Event<br/> |

### QRCodeController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Manage QR code generation and linking to events. <br/> - Handle deletion of QR code data if necessary. | QRCode<br/> Event<br/> |

### ProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display user profile information. | User<br/> |

### ManageProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user to input, edit, and remove information.  <br/> - Allow user to input, edit, and remove profile picture.  <br/> - Allow user to input and edit settings.  <br/>| User<br/> UserController<br/> ||

### DeleteProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admin to delete a profile. | User<br/> UserController<br/> Admin<br/> |

### EventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display event details. | Event |

### JoinEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to join the event waiting list. | Event<br/> User|

### CreateEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allows organizers to create events. <br/> - Generate QR codes. | Event<br/> QRCode |

### EditEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow the event-organizer to edit event details. | Event |

### DeleteEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizer or admin to delete events. | Event |

### PosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display event posters. | Media |

### CreatePosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload event posters. | Media<br/> |

### DeletePosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins or owners of the facility to delete event posters. | Media |

### InvitationFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow entrant to join/decline invitations to an event. | Event<br/> User |

### CancelEntrantFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to cancel an entrant's participation | Event |

### ViewEntrantsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to view all entrants and their status (waiting, chosen, canceled, enrolled) | Event |
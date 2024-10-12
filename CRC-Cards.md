### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications to users for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode <br/> EventFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> EventController  |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> FacilityFragment <br/> CreateEventFragment <br/> DeleteFacilityFragment <br/> FacilityController|

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user. <br/> - Keep list of entered events, and events being waited for. <br/> - Keep list of owned facility and owned events. <br/> - Store profile picture of a user. <br/> - Handle deterministic profile image generation (if no profile picture is provided). <br/> - Store images uploaded by a user. <br/> - Allows/denies user permissions depending on status as entrant, organizer or admin. <br/> - Store user settings (opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/>  UserController <br/>|

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Allows entrants to join the waiting list by scanning the QR code. <br/> - Store hash data of generated QR codes. <br/> - Allow entrants to join the event waiting list thru QR code scanning. | Event<br/> User<br/> |

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, profile picture). <br/> - Handle user settings changes (opt in/out of notifications). | User<br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/> |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle modifications to event information, requirements. <br/> - Handle event poster uploads and updates. <br/> - Handle cancellation and replacement of entrants. <br/> - Handle notifications sent to entrants. | Event<br/> EventFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> |

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to a facility. <br/> - Link facilities to events. | Facility<br/> Event<br/> FacilityFragment <br/> CreateEventFragment <br/> DeleteFacilityFragment <br/> |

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
| - Allow admin to delete a profile. | User<br/> UserController<br/> |

### EventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display event details. | Event<br/> |

### JoinEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to join the event waiting list (i.e. register). | Event<br/> EventController <br/> User <br/>|

### CreateEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allows users to create events (and become an organizer). <br/> | Facility <br/> FacilityController </br>  User <br/> |

### ManageEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow the event-organizer to edit event details. | Event <br/> EventController <br/>  User <br/>|

### DeleteEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an admin to delete events. | Event <br/> EventController <br/>|

### ManagePosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload and update event posters. | Event <br/> EventController <br/> User <br/>|

### InvitationFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow entrant to join/decline invitations to an event. | Event<br/> EventController <br/> User <br/>|

### CancelEntrantFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to cancel an entrant's participation. | Event<br/> EventController <br/> User <br/>|

### ViewEntrantsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to view all entrants and their status (waiting, chosen, canceled, enrolled) | Event <br/>|

### DeleteImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins delete event images (event posters, profile pictures, etc.). | User |
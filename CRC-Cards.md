### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> |

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user.<br/> - Keeps track of user's status as an entrant, organizer and admin.<br/> - For entrants: Keep list of entered events, and events being waited for. <br/> - For organizers: Keep list of owned events and owned facilities. <br/> - Handle profile pictures (upload, removal, deterministic generation) <br/> - User settings (opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/>|


### Media
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle event posters and profile images. <br/> - Manage uploading, editing, and deleting images. <br/> - Automatically generate profile picture if not uploaded. | Event<br/> User<br/> |

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Allows entrants to join the waiting list by scanning the QR code. <br/> - Store hash data of generated QR codes. <br/> - Allow entrants to join the event waiting list thru QR code scanning. | Event<br/> User<br/> |

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, pfp). <br/> - Handle user settings (opt in/out of notifications). <br/> - Handle deterministic profile image generation. | Media<br/> User<br/> |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle event creation, modification, and deletion. <br/> - Manage event participant selection and notifications? <br/> - Handle cancellation and replacement of entrants. | Event<br/> Facility<br/> User<br/> QRCode |

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle facility changes. <br/> - Link facilities to events. | Facility<br/> Event<br/> |

### ImageController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle image changes (uploads, edits, deletions). | Media<br/> User<br/> |

### QRCodeController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Manage QR code generation and linking to events. <br/> - Handle deletion of QR code data if necessary. | QRCode<br/> Event<br/> |

### ProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display user profile information. | User<br/> |

### CreateProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user to input information and create a profile. <br/> - Handle deterministic profile image generation <br/> | User<br/> UserController<br/> |

### EditProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user to edit their profile and settings. | User<br/> UserController<br/> |

### DeleteProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user or admin to delete a profile. | User<br/> Admin<br/> |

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
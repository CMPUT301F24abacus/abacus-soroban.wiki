### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications to users for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode <br/> Image <br/> EventFragment <br/> BrowseEventsFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> ManagePosterFragment <br/> EventController |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> FacilityFragment <br/> BrowseFacilitiesFragment <br/> CreateEventFragment <br/> DeleteFacilityFragment <br/> FacilityController|

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user. <br/> - Keep list of entered events, and events being waited for. <br/> - Keep list of owned facility and owned events. <br/> - Store profile picture of a user. <br/> - Handle deterministic profile image generation (if no profile picture is provided). <br/> - Store images uploaded by a user. <br/> - Allows/denies user permissions depending on status as entrant, organizer or admin. <br/> - Store user settings (opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/> Image <br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/>  UserController <br/> BrowseProfilesFragment|

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Store hash data of generated QR codes. <br/> - Allow QR code scanning functionality. | Event<br/> User<br/> DeleteQRDataFragment <br/> QRCodeController </br>|

### Image
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information related to an image (user who uploaded it, image file). <br/> | Event<br/> Image<br/>  BrowseImageFragment <br/> DeleteImageFragment <br/> ImageController <br/> |

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, profile picture). <br/> - Handle user settings changes (opt in/out of notifications). | User<br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/> |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle modifications to event information, requirements. <br/> - Handle event poster uploads and updates. <br/> - Handle cancellation and replacement of entrants. <br/> - Handle notifications sent to entrants. | Event<br/> EventFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/>  ManagePosterFragment <br/>|

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to a facility. <br/> - Link facilities to events. | Facility<br/> Event<br/> FacilityFragment <br/> ManageEventFragment <br/> DeleteFacilityFragment <br/> CreateEventFragment <br/> |

### QRCodeController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Manage QR code generation and linking to events. <br/> - Handle deletion of QR data. | QRCode<br/> Event<br/> DeleteQRDataFragment<br/> |

### ImageController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to images. <br/> | Event<br/> User<br/> DeleteImageFragment<br/> |

### ProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display user profile information. | User<br/> |

### BrowseProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse profiles | User <br/> |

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
| - Allows users to create events (and become an organizer). <br/> | Facility <br/> FacilityController <br/>  User <br/> |

### ManageEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow the event-organizer to edit event details. | Event <br/> EventController <br/> User <br/>|

### DeleteEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an admin to delete events. | Event <br/> EventController <br/> User <br/>|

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

### BrowseImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event</br>|

### DeleteImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event<br/> ImageController <br/>  |

### DeleteQRDataFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | QRCode<br/> QRCodeController<br/> User<br/>  |

### MainActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Creates new fragments to allow users to view their profile, events, and facility <br/> - Sets up listeners for various UI elements to allow fragments to be displayed when necessary | Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> ProfileFragment <br/> BrowseProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> EventFragment <br/> JoinEventFragment <br/> CreateEventFragment <br/> ManageEventFragment <br/> DeleteEventFragment <br/> ManagePosterFragment <br/> InvitationFragment <br/> CancelEntrantFragment <br/> ViewEntrantsFragment <br/>BrowseImageFragment <br/> DeleteImageFragment <br/> DeleteQRDataFragment   |
### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications to users for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode <br/> Image <br/> EventFragment <br/> BrowseEventsFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/> ManagePosterFragment <br/> EventController <br/> MainActivity |

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> FacilityFragment <br/> BrowseFacilitiesFragment <br/> CreateEventFragment <br/> ManageEFacilityFragment <br/> DeleteFacilityFragment <br/> FacilityController <br/> MainActivity|

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user. <br/> - Keep list of entered events, and events being waited for. <br/> - Keep list of owned facility and owned events. <br/> - Store profile picture of a user. <br/> - Handle deterministic profile image generation (if no profile picture is provided). <br/> - Store images uploaded by a user. <br/> - Allows/denies user permissions depending on status as entrant, organizer or admin. <br/> - Store user settings (opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/> Image <br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/> BrowseEventsFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/> ManagePosterFragment <br/> BrowseFacilitiesFragment <br/> CreateEventFragment <br/> ManageEFacilityFragment <br/> DeleteFacilityFragment <br/> UserController <br/> BrowseProfilesFragment <br/> MainActivity|

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Store hash data of generated QR codes. <br/> - Allow QR code scanning functionality. | Event<br/> User<br/> DeleteQRDataFragment <br/> QRCodeController <br/> MainActivity |

### Image
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information related to an image (user who uploaded it, image file). <br/> | Event<br/> Image<br/>  BrowseImageFragment <br/> DeleteImageFragment <br/> ImageController <br/> MainActivity |

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, profile picture). <br/> - Handle user settings changes (opt in/out of notifications). | User<br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> CreateFacilityFragment <br/> MainActivity |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle modifications to event information, requirements. <br/> - Handle event poster uploads and updates. <br/> - Handle cancellation and replacement of entrants. <br/> - Handle notifications sent to entrants. | Event<br/> EventFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/>  ManagePosterFragment <br/> MainActivity|

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to a facility. <br/> - Link facilities to events. | Facility<br/> Event<br/> FacilityFragment <br/> ManageEventFragment <br/> DeleteFacilityFragment <br/> CreateEventFragment <br/> MainActivity |

### QRCodeController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Manage QR code generation and linking to events. <br/> - Handle deletion of QR data. | QRCode<br/> Event<br/> DeleteQRDataFragment <br/> MainActivity  |

### ImageController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to images. <br/> | Event<br/> User<br/> DeleteImageFragment <br/> MainActivity |

### ProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display user profile information. | User<br/> MainActivity |

### UploadProfilePictureFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to upload and update their profile picture | User <br/> UserController <br/> MainActivity|

### BrowseProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse profiles | User <br/> MainActivity |

### ManageProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user to input, edit, and remove information.  <br/> - Allow user to remove profile picture. <br/>| User<br/> UserController<br/> MainActivity |

### ManageNotificationsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow user to manage notifications received from events, organizers and admins.  <br/>| User<br/> UserController<br/> MainActivity |

### DeleteProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admin to delete a profile. | User<br/> UserController<br/> MainActivity  |

### EventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display event details. | Event<br/> MainActivity |

### UploadPosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload and update their event's poster. | User <br/> Event <br/> EventController <br/> MainActivity|

### BrowseEventsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse events | User <br/> MainActivity |

### JoinEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to join an event waiting list (i.e. register). | Event<br/> EventController <br/> User <br/> MainActivity|

### ConfirmationFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Informs user that their place in an event's waiting list is confirmed. | Event<br/> MainActivity|

### LeaveEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to leave an event waiting list (i.e. register). | Event<br/> EventController <br/> User <br/> MainActivity|

### CreateEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allows users to create events (and become an organizer). <br/> | Facility <br/> FacilityController <br/>  User <br/> MainActivity |

### ManageEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow the event-organizer to edit event details. | Event <br/> EventController <br/> User <br/> MainActivity|

### DeleteEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an admin to delete events. | Event <br/> EventController <br/> User <br/> MainActivity|

###EventQRCodeFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to view & download a QR code from an event. - Allow organizer to enable/disable storing hash data for a QR code. | Event <br/> EventController <br/> User <br/> MainActivity|

###EventMapFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to view entrants' locations on a map.| Event <br/> EventController <br/> User <br/> MainActivity|


###EventSampleFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to set the sample amount for an event. | Event <br/> EventController <br/> User <br/> MainActivity|

### FacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display facility information. | Facility <br/> User<br/> MainActivity |

### BrowseFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse facilities | Facility <br/> User <br/> MainActivity |

### ManageFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizer to input, edit, and remove information about their facility. <br/>| Facility</br> User<br/> FacilityController<br/> MainActivity |

### DeleteFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admin to delete a facility. | Facility</br> User<br/> FacilityController<br/> MainActivity |

### ManagePosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload and update event posters. | Event <br/> EventController <br/> User <br/> MainActivity|

### InvitationFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow entrant to join/decline invitations to sign up for an event once chosen from the waiting list. | Event<br/> EventController <br/> User <br/> MainActivity|

### CancelEntrantFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to cancel an entrant's participation. | Event<br/> EventController <br/> User <br/> MainActivity|

### ViewEntrantsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to view all entrants and their status (waiting, chosen, canceled, enrolled) | Event <br/> MainActivity|

### BrowseImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event<br/> MainActivity|

### DeleteImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event<br/> ImageController <br/> MainActivity |

### DeleteQRDataFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | QRCode<br/> QRCodeController<br/> User<br/> MainActivity  |

###AdminDashBoardActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Creates new fragments to allow users to view their profile, events, and facility <br/> - Sets up listeners for various UI elements to allow fragments to be displayed when necessary | Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> ProfileFragment <br/> BrowseProfileFragment <br/> DeleteProfileFragment <br/> EventFragment <br/>  BrowseEventFragment <br/> DeleteEventFragment <br/> FacilityFragment<br/> BrowseFacilityFragment <br/>  DeleteFacilityFragment<br/> BrowseImageFragment <br/> DeleteImageFragment <br/> DeleteQRDataFragment |

### MainActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| -Dashboard for users. - Let users navitage to entered events, and their facility. - Creates new fragments to allow users to view their profile, events, and facility <br/> - Sets up listeners for various UI elements to allow fragments to be displayed when necessary | Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> ProfileFragment <br/> UploadProfilePictureFragment <br/> ManageProfileFragment <br/> EventFragment <br/> JoinEventFragment <br/> ConfirmationFragment <br/> LeaveEventFragment <br/> CreateEventFragment <br/> ManageEventFragment <br/> UploadPosterFragment <br/>  EventQRCodeFragment <br/> EventMapFragment <br/> EventSampleFragment <br/> InvitationFragment <br/> CancelEntrantFragment <br/> ViewEntrantsFragment </br> ViewEventsFragment <br/>|
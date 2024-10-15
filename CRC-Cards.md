### Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about an event. <br/> - Keep track of entrants who are waiting for the draw of an event. <br/> - Keep track of entrants chosen as attendees of an event. <br/> - Randomly select entrants from waiting list. <br/> - Send notifications to users for event updates. <br/> - Generate QR code for event registration | Facility <br/> User <br/> QRCode <br/> Image <br/> EventFragment <br/> UploadPosterFragment <br/> EventQRCodeFragment <br/> EventMapFragment <br/> EventSampleFragment <br/> BrowseEventsFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/> ManagePosterFragment <br/> ViewEntrants </br> ViewEventsFragment </br> FragmentEventController <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### Facility
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a facility. <br/> - Link facilities to events and organizers. | Event <br/> User <br/> FacilityFragment <br/> BrowseFacilitiesFragment <br/> CreateEventFragment <br/> ManageFacilityFragment <br/> DeleteFacilityFragment <br/> FacilityController <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### User
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information about a user. <br/> - Keep list of entered events, and events being waited for. <br/> - Keep list of owned facility and owned events. <br/> - Store profile picture of a user. <br/> - Handle deterministic profile image generation (if no profile picture is provided). <br/> - Store images uploaded by a user. <br/> - Allows/denies user permissions depending on status as entrant, organizer or admin. <br/> - Store user settings (opt out of notifications) | Event<br/> Facility<br/> Media <br/> QRCode <br/> Image <br/> ProfileFragment <br/> ManageProfileFragment <br/> UploadProfilePictureFragment </br> ConfirmationFragment </br> NotificationFragment </br> DeleteProfileFragment <br/> CreateFacilityFragment <br/> BrowseEventsFragment <br/> DeleteEventFragment <br/> ManageEventFragment </br> UploadPosterFragment <br/> EventQRCodeFragment <br/> EventMapFragment <br/> EventSampleFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/> ManagePosterFragment <br/> BrowseFacilitiesFragment <br/> CreateEventFragment <br/> ManageFacilityFragment <br/> DeleteFacilityFragment <br/> ViewEntrants </br> ViewEventsFragment <br/> UserController <br/> BrowseProfilesFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### QRCode
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Generate QR code linked to event. <br/> - Store hash data of generated QR codes. <br/> - Allow QR code scanning functionality. | Event<br/> User<br/> DeleteQRDataFragment <br/> QRCodeController <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity |

### Image
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Store information related to an image (user who uploaded it, image file). <br/> | Event<br/> Image<br/>  BrowseImageFragment <br/> DeleteImageFragment <br/> ImageController <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### UserController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user profile changes (email, name, profile picture). <br/> - Handle user settings changes (opt in/out of notifications). | User<br/> ProfileFragment <br/> ManageProfileFragment <br/> DeleteProfileFragment <br/> UploadProfilePictureFragment </br> ConfirmationFragment </br> NotificationFragment </br> CreateFacilityFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity |

### EventController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle modifications to event information, requirements. <br/> - Handle event poster uploads and updates. <br/> - Handle cancellation and replacement of entrants. <br/> - Handle notifications sent to entrants. | Event<br/> EventFragment <br/> DeleteEventFragment <br/> ManageEventFragment <br/> UploadPosterFragment <br/> EventQRCodeFragment <br/> EventMapFragment <br/> EventSampleFragment <br/> JoinEventFragment <br/> LeaveEventFragment <br/>  ManagePosterFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### FacilityController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to a facility. <br/> - Link facilities to events. | Facility<br/> Event<br/> FacilityFragment <br/> ManageEventFragment <br/> DeleteFacilityFragment <br/> CreateEventFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### QRCodeController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Manage QR code generation and linking to events. <br/> - Handle deletion of QR data. | QRCode<br/> Event<br/> DeleteQRDataFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity |

### ImageController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Handle user's changes to images. <br/> | Event<br/> User<br/> DeleteImageFragment <br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### ProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display user profile information. | User<br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity |

### UploadProfilePictureFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow users to upload and update their profile picture | User <br/> UserController <br/> MainActivity|

### BrowseProfileFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse profiles | User <br/> AdminDashBoardActivity |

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
| - Allow admin to delete a profile. | User<br/> UserController<br/> AdminDashBoardActivity  |

### EventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display event details. | Event<br/> MainActivity <br/> OrganizerDashBoardActivity <br/> AdminDashBoardActivity|

### UploadPosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload and update their event's poster. | User <br/> Event <br/> EventController <br/> MainActivity|

### BrowseEventsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse events | User <br/> AdminDashBoardActivity |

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
| - Allows users to create events (and become an organizer). <br/> | Facility <br/> FacilityController <br/>  User <br/> OrganizerDashBoardActivity |

### ManageEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow the event-organizer to edit event details. | Event <br/> EventController <br/> User <br/> OrganizerDashBoardActivity|

### DeleteEventFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an admin to delete events. | Event <br/> EventController <br/> User <br/> AdminDashBoardActivity|

###EventQRCodeFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to view & download a QR code from an event. - Allow organizer to enable/disable storing hash data for a QR code. | Event <br/> EventController <br/> User <br/> OrganizerDashBoardActivity|

###EventMapFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to view entrants' locations on a map.| Event <br/> EventController <br/> User <br/> OrganizerDashBoardActivity|


###EventSampleFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow an organizer to set the sample amount for an event. | Event <br/> EventController <br/> User <br/> OrganizerDashBoardActivity|

### FacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Display facility information. | Facility <br/> User <br/> OrganizerDashBoardActivity <br/> AdminDashBoardDashBoardActivity |

### BrowseFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse facilities | Facility <br/> User <br/> AdminDashBoardActivity |

### ManageFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizer to input, edit, and remove information about their facility. <br/>| Facility</br> User<br/> FacilityController<br/> OrganizerDashBoardActivity |

### DeleteFacilityFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admin to delete a facility. | Facility</br> User<br/> FacilityController<br/> AdminDashBoardActivity |

### ManagePosterFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow organizers to upload and update event posters. | Event <br/> EventController <br/> User <br/> OrganizerDashBoardActivity|

### InvitationFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow entrant to join/decline invitations to sign up for an event once chosen from the waiting list. | Event<br/> EventController <br/> User <br/> MainActivity|

### CancelEntrantFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to cancel an entrant's participation. | Event<br/> EventController <br/> User <br/> OrganizerDashBoardActivity|

### ViewEntrantsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow event organizers to view all entrants and their status (waiting, chosen, canceled, enrolled) | User</br> Event <br/> OrganizerDashBoardActivity|

### ViewEventsFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow entrants to view events they are waiting for and have entered. - Allow organizers to view events they have scheduled. | User</br> Event <br/> MainActivity </br> OrganizerDashBoardActivity|

### BrowseImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to browse images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event<br/> AdminDashBoardActivity|

### DeleteImageFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | Image <br/> User<br/> Event<br/> ImageController <br/> AdminDashBoardActivity |

### DeleteQRDataFragment
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Allow admins to delete images (event posters, profile pictures, etc.). | QRCode<br/> QRCodeController<br/> User<br/> AdminDashBoardActivity  |

###AdminDashBoardActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Dashboard for admins. <br/> - Sets up listeners for various UI elements to allow fragments to allow admins to perform various actions. | Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> ProfileFragment <br/> BrowseProfileFragment <br/> DeleteProfileFragment <br/> EventFragment <br/>  BrowseEventFragment <br/> DeleteEventFragment <br/> FacilityFragment<br/> BrowseFacilityFragment <br/>  DeleteFacilityFragment<br/> BrowseImageFragment <br/> DeleteImageFragment <br/> DeleteQRDataFragment |

###OrganizerDashBoardActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Dashboard for organizers. <br/> - Sets up listeners for various UI elements to allow fragments to allow organizers to perform various actions. |Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> EventFragment <br/> CreateEventFragment <br/> ManageEventFragment <br/> UploadPosterFragment <br/>  EventQRCodeFragment <br/> EventMapFragment <br/> EventSampleFragment <br/> CancelEntrantFragment <br/> ViewEntrantsFragment </br> ViewEventsFragment <br/> |

### MainActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| -Dashboard for users. - Let users navigate to entered events, and their facility. - Creates new fragments to allow users to view their profile, events, and facility <br/> - Sets up listeners for various UI elements to allow fragments to be displayed when necessary. | Event <br/> User<br/> Facility <br/> QRCode <br/> Image <br/> UserController <br/>EventController <br/> FacilityController <br/> QRCodeController <br/> ImageController <br/> ProfileFragment <br/> UploadProfilePictureFragment <br/> ManageProfileFragment <br/> EventFragment <br/> JoinEventFragment <br/> ConfirmationFragment <br/> LeaveEventFragment <br/> InvitationFragment </br> ViewEventsFragment <br/>|
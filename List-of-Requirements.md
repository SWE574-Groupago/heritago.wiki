## Heritago
The objective of the Cultural Heritage Project is to assist the sustainable management of the country's cultural heritage in order to develop cultural tourism and, in time, gain additional revenues, through: (i) enhancement of the legal framework, development of policies, and strengthening of cultural institutions capacity to enable efficient management of the country's cultural assets; (ii) development and marketing of cultural products, including promotion and communication programs; and (iii) improving infrastructure and management of archaeological and historic sites to increase their appeal and tourism potential.

## List of Definitions
Annotation: Annotation is the web annotation that is an online annotation associated with a web resource.
Authenticated User: An “authenticated user” is a user that has logged into the system.
Flag: Concept for digitally marking a content by a user.
Moderator: A person that is responsible for editorial issues of the system or managing the users. 
Registered User: A “registered user” is a user that has an account registered to Heritago.
User: A “user” is any person accessing Heritago.

## Functional Requirements

1. User Account Operations
   1. User shall provide their username, email and password while creating a new account.
   2. User shall login to their account using username and password.
   3. User shall be able to update their user name, e-mail and password.
   4.User shall be able to reset their password by using their email address.
   5.Registered user shall have a portfolio page that includes all the cultural heritage items and annotations created by them.
2. Creating Cultural Heritage Items
   1. Authenticated user shall be able to create new cultural heritage items by providing title, description, origins, tags, audio, locations, images and videos.


3. Deleting Cultural Heritage Items
   1. Authenticated user shall be able to delete their own cultural heritage item.
4. Editing Cultural Heritage Items
   1. Authenticated user shall be able to edit their own cultural heritage item.
5. Displaying Cultural Heritage Items
   1. The system shall display the total number of annotations, heritage item creator's name, item description, basic information and multimedia sections.
   2. The system shall emphasize the annotated sections in a heritage item description.
   3. User shall be able to view the multimedia items in a popup window by clicking the related thumbnail in the “Multimedia” section.
   4. System shall display more images in the “Multimedia” section each time the “More” button is clicked.
5. Displaying Annotations
   1. User shall be able to see alternative annotations on a specific section in the description if multiple annotations are provided in the same section.
   2. User shall be able to see the existing annotations in the multimedia item, through the enlarged multimedia item popup window.
   3. User shall be able to distinguish different annotations made for the same point or location in an image and a video.
   4. User shall be able to filter annotations for a specific user or date.
6. Searching
   1. Searching cultural heritage items
   2. User shall be able to search for a cultural heritage item by name.
   3. User shall be able to use advanced search for searching cultural heritage items by date, time interval, origin, specific user.
7. Searching annotations
   1. User shall be able to search among their annotations by entering a keyword.
8. Creating Annotations
   1. Authenticated user shall add annotations to the cultural heritage items that they have created or the cultural heritage items created by other users.
   2. Annotations shall be in the format of text, image, video, audio and location and any web resource shall be annotated with any kind of web resource which is supported by W3 Web Annotation Standards.
      1. Text annotations shall be in rich text format, which shall allow a user to underline, make italic or bold a certain text.
      2. While annotating an image, user shall be able to indicate an area (a square, a rectangle, a circle, an ellipse or a polygon) with a desired color.
      3. Video annotations shall support the following types (These types are described and visualized in this video by YouTube ):
         Speech bubble: for creating pop-up speech bubbles with text.
         Spotlight: for highlighting areas in a video; when the user moves the mouse over these areas the text you enter will appear.
         Note: for creating pop-up boxes containing text.
         Title: for creating a text overlay to title the video.
         Label: for creating a label to call out and name a specific part of the video.
9. Deleting Annotations
   1. Authenticated user shall be able to delete their own annotations.
10. Editing Annotations
   1. Authenticated user shall be able to edit their own annotations.
11. Preventing Abuses
   1. There shall be a flagging system which will allow users to report abuse in the system.
      1. User shall be able to flag any annotation.
      2. User shall provide an abuse type while flagging an annotation.
      3. The moderators of the system shall be able to edit or remove the abusive content.
   2. System shall implement a “kick out” or “ban system” (might only be a warning) which will be operated by the moderators of the system.

## Non-functional requirements
1. The system shall be both resource-efficient and scalable. That is, as the number of users increases, the system, by adding new resources,  shall work as if there is only one user. This scalability shall be satisfied in a distributed manner. 
2. The system shall be usable. In other words, user shall not need to be trained to use the system. The first time a user browses a heritage item, they will be provided with an introduction sequence which shows the annotation process.
3. The system shall adopt and follow certain quality standards such as W3C Html/XHtml Markup Standards, most common coding/documenting styles (for instance PEP8 for Python).
4. The system shall have responsive user interfaces so that it can be more accessible. It shall support modern web browsers such as Firefox or Chrome and their corresponding mobile versions. 
5. The system shall run on a *unix based operating system such as Ubuntu, Debian or OSX.
6. The system shall use and contain only open source technologies, libraries, and tools.
7. The system shall be fast enough not to bother its users. Any user interaction shall not take longer than 3 seconds in a local development environment, except for 3rd party API transactions.
8. The system shall expose an HTTP RESTful API which supports every user interaction which can also be done via the user interfaces of the system. This API shall have complete documentation.
9. The system shall have unit tests and functional tests for the back-end side. Test coverage shall be at least 70%
10. The system shall be able to be deployed in a virtual environment which is completely isolated from operating systems.
11. The system must follow the W3 Web Annotation Standards. Three basic  recommendations of W3 (data model, vocabulary and protocol) must be implemented. The MUSTs of the standards must be strictly followed. The 23 February 2017 version must be used for all of them.
12. Software developments related with annotations shall be performed in accordance with W3C Linked Data Platform standards.

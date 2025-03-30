## Welcome to my CS690-finalproject home page!

### Actors: 
Apartment Manager/ Residents

### Business Requirement
BR1: To create software that organizes and effectively disseminates information to residents at the apartment complex. The software should allow residents to be able to:
* Introduce themselves
* see announcements from management applicable to all residents
* community events
* carpool signup
* general information shared by residents to residents

### Use Cases
Use Case 1: Collect resident data
* ID: UC1
* Actor: Apartment Manager/ resident
* Flow: 
     1. apartment manager provides link to each resident to the app for residents to choose to sign 
        up/ create a log-in

Use Case 2: announcements to all residents from apartment management
* ID: UC2
* Actor: apartment manager
* Flow:
     1. Apartment manager has an admin login to the system
     2. Apartment manager can post announcements to all residents that are displayed within the app upon login

Use Case 3: resident engagement for community events
* ID: UD3
* Actor: Residents
* Flow:
     1. Resident logs into the system
     2. Tab for Community Events that residents can view, create or sign up for
     3. Tab for carpool school drop-off
     4. Tab for residents to post general information to share with other residents

### Functional Requirements

Functional requirements for UC1
* [FR1: Each current and new resident receives a link to the app from management.](https://github.com/LittleBo22/-CS690-finalproject/issues/1)
* FR2: Resident fills out basic information about self to set up a profile - High
* FR3: Resident creates a username and password - High
* FR4: The system stores each resident’s profile, username and password - High

Functional requirements for UC2
* FR1: The system allows for admin login to create/ post a new announcement - Medium
* FR2: Apart Manager enters the information that should be displayed to all residents
* FR3: System saves and displays announcements until a new announcement is posted by the apartment manager. -High

Functional requirements for UC3
* FR1: Resident signs into the system -low
* FR2: Resident can select whichever tab they want to view - low
* FR3: Each tab displays information relevant to the topic (Events, Carpool school dropoff, general) - medium
* FR4: Residents can view, create their own posts, sign up - medium
* FR5: The system saves info if the user decides to create or sign up for events in their profile - high

### Non-Functional Requirements

Non-functional requirements for UC1:
* NF1: The app should be easily accessible to all residents (ie: through app download, website url, QR code) - medium
* NF2: The set up process to create a profile shouldn’t have too many questions -medium
* NF3: The login screen should be simple and easy to enter username and password -medium
* NF4: The app should be easily to navigate once logged in - low

Non-functional requirements for UC1:
* NF1: On the main screen of app there is an option for admin or resident login - low
* NF2: Once apart manager logs in there should be a tab for announcements - medium
     1. Apart Manager enters information for announcement and saves it
* NF3: Information is displayed to each resident once they log in- medium
     1. Maybe there is a way for the user to not have the announcement displayed??

Non-functional requirements for UC3:
* NF1: A tab for Events - this displays any events happening within the community that residents that view, sign up to participate, or post their own event -High
* NF2: A tab for Carpool - school dropoff - this should display those that
 are being picked up: child’s name, parent’s name, address and who is driving. Maybe this is done in a calendar? - HIgh
* NF3: A tab for general information - this is a catchall tab where residents can post information general to the community (ie: lost cat, help painting shed, etc) - High
* NF4: The system should save changes as residents make changes to either making a new post or signing up for something. -High





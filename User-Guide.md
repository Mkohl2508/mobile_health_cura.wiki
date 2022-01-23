The front-end was created with Flutter, while the back-end uses Firebase. It has been implemented a sign in for the user, the user can add patients, rooms, wounds and wound entries. The user can access patient data, read notifications, mark them as in progress and mark them as done. The notifications are triggered by the passage of time. This is also displayed in the following use-case diagram.

[[https://github.com/Mkohl2508/mobile_health_cura/blob/main/Documentation/Diagrams/Github_Wiki/user_guide.png]]

In the following a detailed description of each screen and how the user can interact with it is given.

## Login Screen
In the top left corner of the login in screen is the logo of Cura. Below are two text fields where the user can enter their email address as their username and their password. At the moment the only registered user is a test user with thehttps://github.com/Mkohl2508/mobile_health_cura/blob/main/Documentation/Diagrams/Github_Wiki/user_guide_2.png username ‘aziz@test.de’ and the password ‘123456’. If the credentials are entered correctly the user can login by clicking the ‘Login’ button. With that they proceed to the Patient List Screen. The ‘Sign Up’ Button has no functionality so far.

## Patient List Screen
On the Patient List Screen a list of all the rooms currently in the database for the nursing home are displayed. If the user clicks on one of the rooms a drop down is extended which contains all the patients inside the chosen room. The user can then click on one of the patients to go to the Patient Screen of that patient. At the bottom of the screen there is a menu bar where the user can switch to the Calendar Screen or the Notification Screen. In the bottom right corner is an expandable floating action button. When the button is tapped it opens two floating action buttons, the upper one to get to the Add Patient Screen and the lower one to get to the Add Room Screen.

## Profile Screen
The Profile Screen contains the personal information of the user, that includes the name, birthdate and address as well as a picture. In the right hand corner is a floating action button which the user can use to log out of the application

## Notification Screen
This screen displays the notifications the nurses get. Each Notification contains the name of the patient, the location of the wound and a small description on why the notification is displayed. Below the information is a button with Start. If the nurse wants to check what the notification tells her then she clicks on start. The nurse is then added to the Notification. If she is done with the task she returns to the Notification Screen and taps the now displayed Button “Done”.

## Add Patient Screen
In this screen the user can add a new patient to the database of the nursing home. It provides an interface to add a picture, the first and last name, a phone number, a birthdate through a datepicker and the patient room. The rooms are displayed through a dropdown. It is added to the database by clicking the ‘Save’ button at the bottom. If one of the fields that are not optional is not filled the fields border gets red and the user gets a message of what is missing.

## Add Room Screen
In this screen the user can add a new room to the database of the nursing home. To do that they have to enter a room name and a room number.  It is added to the database by clicking the ‘Save’ button at the bottom. If one of the fields that are not optional is not filled the fields border gets red and the user gets a message of what is missing.

## Patient Screen
The Patient Screen displays all the important information of one patient. At the top is a picture of the patient. Below that are personal information like the first and last name, the date of birth and the place of residence displayed. Below that all the important information of the attending doctor is displayed that includes the title, first and last name, date of birth, location of the doctor's office  and the phone number. At the bottom of the screen the user can open the patient record.

## Patient Record Screen
The Patient Record Screen displays a list of possible things that can be documented for the patient. At the moment the application is focused only on the documentation of wounds but here the patient record could easily be expanded to document further information on the patient. To demonstrate that tiles have been added not only for the wounds but also for medication and emergency contacts but so far only the tile for the wounds is functional. If the user clicks on the wound tile they get to the Wound Overview Screen.

## Wound Overview Screen
This screen displayed all of the wounds registered in the database for this patient. It is separated into two parts. The first displays all the current wounds which are still in the process of healing. The second part displays all the wounds that have already healed. Each tile displays the name of the wound where it is located and when it has been created. When the user taps on of the wounds they go to the Wound Information Screen. In the bottom right corner of the screen is a floating action button this button leads the user to the Add Wound Screen.

## Wound Information Screen
The wound information screen displays all the entered entries of the chosen wound. At the top the date of the entry is displayed and the user can switch with arrows between the different entries. Below that are the pictures of the entry. The user can change between the different pictures by swiping to the left or right. By clicking on the pictures they can get the picture to full screen and have the ability to zoom in or out on the picture. Below the picture is a scale which displays the pain level of the patient. Then comes all the important information of the wound entry. That includes if the wound is open or closed, what phase of healing the wound is in, how long wide and deep the wound is, what the edges look like, what the wounds smell is and what the exudate of the wound looks like. In the bottom right corner of the screen is a floating action button. If tapping it the user gets to the Add Wound Entry Screen.

## Add Wound Screen
Through this screen the user can add a new wound. It always takes the current date as the starting date. The user then has to add the wound type, location and what the wound form looks like. The wound form can be chosen from a dropdown menu as either rectangle, ellipse or undefined. The wound can be added to the database by tapping the ‘Save’ button at the bottom of the screen. If one of the fields has not been filled the user gets a message with the fields that are missing.

## Add Wound Entry Screen
On this screen a new wound entry can be added. For that the user has to enter a picture of the wound, the pain level of the patient, if the wound is open or closed, how long, wide and deep the wound is, what the wound edge looks like, if the wound smells odd and what the wound exudate looks like. The entry gets added to the database with the current date when the user taps the ‘Save’ button at the bottom of the screen. If one of the fields has not been filled the user gets a message with the fields that are missing.

In the following the above described screens are shown.

[[https://github.com/Mkohl2508/mobile_health_cura/blob/main/Documentation/Diagrams/Github_Wiki/user_guide_2.png]]

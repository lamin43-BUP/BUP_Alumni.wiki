# Project Title: BUP Alumni 

### 1. Team Members:
1. MD. Hasibul Islam Mitul (2254901031) 
2. Samia Maliha Lamin (2254901043) 
3. Ishrat Jahan Binti (2254901071) 
4. Anika Tasnim Mrittika (2254901115) 



### 2. Overview of the Project: 

The BUP Alumni platform is a web-based system designed to enhance networking, resource sharing, and community engagement among alumni and current students of Bangladesh University of Professionals (BUP). It creates a centralized digital hub where users can stay connected, access valuable services, and strengthen professional as well as personal bonds within the BUP community. The platform bridges the gap between alumni and students by providing opportunities for mentorship, career guidance, and collaborative growth.

Story/Goal: The platform enables alumni and students to connect, participate in mentorship programs, attend virtual events, access blood bank services, and communicate via live chat.

Target Platform: Web application, responsive across desktop, mobile and tablet.





### 3. Project Flow Screens and Flow

The project consists of several screens that users navigate between:

Homepage (index.html) – Entry point with overview and image slider.

Login / Signup – Authentication system for alumni and students.

Profile Page – Personal dashboard with profile editing and upload options.

Mentorship Pages – Alumni-student mentorship sections.

Events Pages – Event listings and registration (separate for alumni and students).

Blood Bank – Donor availability and emergency support service.

Live Chat – Communication between alumni and students.

Statistics Page – Displays alumni growth and participation.

Contact/About Pages – General project details and inquiry form.

Basic Flow Example:
Homepage → Signup → Login → Profile → Events → Mentorship → Blood Bank → Live Chat → Logout

![alt](images/project_flow.jpg)

### 4. User Interface

Signup:
![alt](images/sign-up.jpg)


Profile Page:
![alt](images/profile.jpg)



Events Page:
![alt](images/Events.jpg)

Mentorship for Alumni:

![alt](images/mentorship.jpg)

Blood Bank:





### 5. Usage
User Login:
When a user enters valid credentials on the login page, the system verifies them against the database. Upon success, the system creates a secure session cookie and redirects the user to their respective dashboard (alumni or student). If the credentials are invalid, an error message is displayed.

User Registration:
A new user fills in the signup form with their details and role (alumni/student). The system validates the input, hashes the password, and stores the data in the database. The user is then allowed to log in with their new credentials.

Profile Management:
A logged-in user can update their profile details, including uploading a profile picture. The system saves the updated details to the database and validates file uploads to ensure correct format and size.

Event Registration:
A user browsing events can view event details and register. The system records the registration in the database, ensuring no duplicate entries are created. The user sees a confirmation message.

Mentorship (Alumni):
Alumni can create mentorship offers, which the system stores in the database. They can view, edit, or delete these offers, and manage student applications by approving or rejecting them. Session schedules are created and saved once an application is approved.

Mentorship (Student):
Students can view available mentorship offers and submit applications. The system records these applications and updates their status (pending/approved/rejected) once the alumnus makes a decision.

Blood Bank:
Donors can register their availability, and the system stores their details in the database. Other users can search for donors by blood type. Contact information is displayed only for logged-in users.



### 6. Assets
The platform requires the following assets to ensure proper branding and user experience:

Logos and Icons: University logo for header and footer to keep branding and this can be collected from BUP academic websites and Facebook pages. Navigation icons for home, profile, events, mentorship, blood bank, chat, and statistics. Action icons such as edit, delete, approve, reject, register, and upload.

Images: Homepage slider and banner images to show alumni and campus activities. Background images for mentorship, blood bank, chat, and other sections. Event-related posters and thumbnails for announcements. Profile picture uploads for users, with default placeholders when no photo is given.

Fonts and Styling: Google Fonts for clean and simple text. Tailwind CSS classes for layout, spacing, and responsive design. Font Awesome icons for a uniform look across the platform.

Other Media: Notification sounds for alerts. Placeholder avatars for profiles and simple visuals to keep the design complete.

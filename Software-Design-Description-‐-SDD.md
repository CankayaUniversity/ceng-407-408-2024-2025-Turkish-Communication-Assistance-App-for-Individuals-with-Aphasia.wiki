# 1. Introduction
## 1.1. Purpose
The purpose of this Software Design Document (SDD) is to provide a comprehensive overview of the architectural and design decisions made for the Aphasia Communication Aid Application. This document serves as a detailed reference to guide the development team, ensuring that the functional and non-functional requirements are effectively addressed in the system design. It outlines the strategies and components used to create an accessible and efficient application tailored to the needs of individuals with aphasia, taking into account their physical and cognitive limitations. The SDD is intended for the development team to ensure accurate implementation, project stakeholders to validate the alignment of the design with project goals, the quality assurance team to facilitate effective testing, and future developers to support maintenance and further development.

## 1.2. Scope
This Software Design Document (SDD) covers the following aspects:

System Architecture: Describes the overall architecture of the application, including components such as clients, application server, and database server.
User Interface Design: Details the design of screens and interface components.
High-Level Design: Defines the core modules of the application and their interactions.
Low-Level Design: Provides technical details and the internal workings of each module.
Database Design: Includes the data model, E-R diagram, and the structure of database tables.
References: Lists the resources and materials used in the development and design process.
This document does not include specific implementation details such as coding practices, third-party libraries, or deployment instructions.

## 1.3. Definitions, Acronyms, and Abbreviations
This section provides definitions of key terms, acronyms, and abbreviations used in the Software Design Document (SDD) to ensure clarity and proper interpretation.

SDD: Software Design Document - A document outlining the design and architecture of a software system.
UI: User Interface - The visual and interactive components through which users interact with the application.
DB: Database - A structured collection of data stored and managed electronically.
E-R Diagram: Entity-Relationship Diagram - A graphical representation of entities and their relationships in a database.
API: Application Programming Interface - A set of protocols and tools for building and interacting with software applications.
Offline Mode: A feature allowing the application to function without an active internet connection.
Aphasia: A language disorder affecting a person's ability to communicate, often caused by brain injury.
Further terms and acronyms may be detailed in an appendix or referenced from external documentation as necessary.

## 1.4. References
This section lists all documents and resources referenced in this Software Design Document (SDD). It provides the necessary details for identifying and obtaining these references.

IEEE Standard 1016-2009
Title: IEEE Standard for Information Technology - Systems Design - Software Design Descriptions
Date: June 25, 2009
Publishing Organization: IEEE
Source: [IEEE Xplore](https://ieeexplore.ieee.org/Xplore/home.jsp)

Aphasia Research Report
Title: Communication Challenges and Solutions for Individuals with Aphasia
Report Number: N/A
Date: 2023
Publishing Organization: Aphasia Institute
Source: [Aphasia Institute](https://www.aphasia.ca/)

Database Design Principles
Title: Database System Concepts (7th Edition)
Report Number: N/A
Date: 2020
Publishing Organization: McGraw-Hill Education
Source: [McGraw-Hill Education](https://www.mheducation.com/)

UI/UX Design Guidelines
Title: Material Design Guidelines
Report Number: N/A
Date: 2024
Publishing Organization: Google

## 1.5. Overview
This Software Design Document (SDD) provides a comprehensive description of the architectural and design elements of the Aphasia Communication Aid Application. It serves as a detailed guide for developers, stakeholders, and quality assurance teams, ensuring alignment on system implementation and functionality. The SDD is organized to facilitate ease of understanding and navigation.

The document is structured as follows:

Introduction: Defines the purpose, scope, intended audience, and references used in the document.
Architecture: Describes the high-level system architecture, including components such as clients, application servers, and database servers.
User Interface Design: Details the design and layout of application screens, focusing on usability and accessibility.
High-Level Design: Provides an overview of the core modules and their interactions within the application.
Low-Level Design: Explains the technical specifics of each module, including detailed workflows and interactions.
Database Design: Includes the entity-relationship diagram and a detailed description of database tables.
References: Lists all documents and resources referenced throughout the SDD for further reading and validation.
The document is organized into clearly defined sections to ensure logical flow and readability, enabling the audience to easily locate specific details and understand the system's design comprehensively.

# 2. Architecture
## 2.1. Clients
### 2.1.1. Mobile Phones
Minimum requirements:

Operating System (OS): Android 9.0 (Pie) or higher, iOS 13 or higher
Memory (RAM): At least 2 GB
Storage: At least 100 MB of free space
Screen: 5 inches or larger, 720x1280 resolution
Internet Connection: Not required (optimized for offline use)
Additional Hardware: Touchscreen support
### 2.1.2. Tablets
Minimum requirements:

Operating System (OS): Android 9.0 (Pie) or higher, iPadOS 13 or higher
Memory (RAM): At least 3 GB
Storage: At least 150 MB of free space
Screen: 7 inches or larger, 1280x800 resolution
Internet Connection: Not required (optimized for offline use)
### 2.1.3. Personal Computers
Minimum requirements:

Operating System (OS): Windows 10, macOS Catalina or higher
Memory (RAM): At least 4 GB
Storage: At least 200 MB of free space
Screen: 13 inches or larger, 1366x768 resolution
Internet Connection: Not required (optimized for offline use)
Additional Hardware: Mouse and keyboard

## 2.2. Application Server
Minimum requirements:

Operating System (OS): Ubuntu 20.04 LTS, CentOS 8, or Windows Server 2019
Memory (RAM): At least 8 GB
Storage: At least 50 GB SSD
Processor: Dual-core 2.5 GHz or higher
Network: 1 Gbps network connection
Additional Software: Node.js (v18 or higher), Nginx or Apache
## 2.3. Database Server
Minimum requirements:

Operating System (OS): Ubuntu 20.04 LTS, CentOS 8, or Windows Server 2019
Memory (RAM): At least 16 GB
Storage: At least 100 GB SSD (scalable)
Processor: Quad-core 3.0 GHz or higher
Network: 1 Gbps network connection
Additional Software: PostgreSQL 14 or higher, or MySQL 8.0 as an alternative

# 3. User Interfaces
## 3.1 Greetings Screen

Greeting Text: Displays "Merhaba" as a welcoming text at the top of the screen.
Apple Login Button: Button labeled "Apple Hesabı ile Giriş" to log in using an Apple account.
Google Login Button: Button labeled "Google Hesabı ile Giriş" to log in using a Google account.
## 3.2 Create Profile
Application Title: Displays "Apphasia" at the top of the screen.
Patient Profile Button: Button labeled "Hasta Profili Oluştur" to create a new patient profile.
Caretaker Profile Button: Button labeled "Bakıcı Profili Oluştur" to create a new caretaker profile.
## 3.3 Simple Main Page
Patient Routine Button: Allows the user to access the patient’s daily routine.
Drawing Mode Button: Enables the user to express themselves through drawing.
Typing Mode Button: Allows the user to type text using the keyboard for communication.
Home Button: Icon representing the home screen navigation.
Write Button: Icon for accessing text or note-based tools.
Call Caretaker Button: Central circular button labeled "Bakıcı Çağır" to call the caretaker.
ABC Icon: Switches to the typing mode.
## 3.4 Drawing Screen
Screen Title: Displays "Çizim" at the top of the screen.
Pen Icon: Allows the user to draw on the screen.
Eraser Icon: Allows the user to erase parts of the drawing.
Color Picker Icon: Enables the user to select different colors for drawing.
Drawing Canvas: A blank area where the user can create drawings.
ABC Icon: Switches to the typing mode.
Home Button: Icon representing the home screen navigation.
## 3.5 Patiente Routine Screen
Icons and Buttons:
Tıbbi Şikayetler: Button with an icon of a stethoscope to log or view medical complaints.
Duygular: Button with an emotion chart icon to express or select feelings.
İlaç: Button with a medication icon to manage and track medicines.
Ben: Button with a personal avatar icon to access self-related routines.
Basit Diyaloglar: Button with speech bubbles icon to navigate to simple dialogues for communication.
Scroll Bar: Horizontal scroll bar at the bottom for accessing additional categories if needed.
## 3.6 Routine Detail Screen
Option Buttons:
Deniz Kenarı: Button for choosing "Beach."
Şehir Merkezi: Button for choosing "City Center."
Orman / Doğa: Button for choosing "Forest / Nature."
Confirm Button: Button labeled "Tamam" to confirm the user's selection.
Back Button: An arrow icon at the top-left corner to navigate back to the previous screen.
ABC Icon: Switches to the typing mode.
Home Button: Icon representing the home screen navigation.
## 3.7 Routine Detail Screen 2
Question Text: Displays the question "Ne Yemek İstersin?" to ask the user what they would like to eat.
Option Buttons: Provides four options for the user to select:
Et (etc.): Button for choosing "Meat."
Confirm Button: Button labeled "Tamam" to confirm the user's selection.
Back Button: An arrow icon at the top-left corner to navigate back to the previous screen.
ABC Icon: Switches to the typing mode.
## 3.8 Routine Add/Delete
Add Routine Button: A large "+" icon to add a new routine to the list.
Save Button: Button labeled "Kaydet" to save the changes made to routines.
Trash Icons: Allows the user to delete individual routines by clicking on the trash icon next to them.
Routine Cards: Displays a grid of existing routines with icons and labels.
Home Button: Icon representing the home screen navigation.
Back Button: An arrow icon at the top-left corner to navigate back to the previous screen.
## 3.9 Routine Deleted Screen
Popup Window: Displays a confirmation message in a modal-style window.
Message: Displays "Rutin Başarıyla Silindi" confirming the successful deletion of a routine.
Icon: Green checkmark icon to indicate success.
Close Button: An "X" button at the top-right corner to close the popup.
Back Button: An arrow icon at the top-left corner to navigate back to the previous screen.
Home Button: Icon representing the home screen navigation.
## 3.10 Routine Added Screen
Popup Window: Displays a confirmation message in a modal-style window.
Message: Displays "Rutin Başarıyla Eklendi" confirming the successful addition of a routine.
Icon: Green checkmark icon to indicate success.
Close Button: An "X" button at the top-right corner to close the popup.
Back Button: An arrow icon at the top-left corner to navigate back to the previous screen.
Home Button: Icon representing the home screen navigation.
## 3.11 Send Notification to Caretaker
Popup Window: Displays a confirmation message in a modal-style window.
Message: Displays "Bakıcıya bildirim gönderildi" confirming that a notification has been sent to the caretaker.
Close Button: An "X" button at the top-right corner to close the popup.
Home Button: Icon representing the home screen navigation.
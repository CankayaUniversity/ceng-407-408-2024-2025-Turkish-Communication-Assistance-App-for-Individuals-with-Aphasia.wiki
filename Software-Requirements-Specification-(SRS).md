
### **SENG 491 – 492 Graduation Project SRS**

**ÇANKAYA UNIVERSITY**

**Software Engineering Department**  
**Computer Engineering Department**


---

### **Table of Contents**
1. **Introduction**  
   1.1 Purpose  
   1.2 Scope  
   1.3 Definitions, Acronyms, and Abbreviations  
   1.4 References  
   1.5 Overview  
   1.6 Version History  
2. **Overall (General) Description**  
   2.1 Product Perspective  
   2.1.1 System Interfaces  
   2.1.2 User Interfaces  
   2.1.3 Hardware Interfaces  
   2.1.4 Software Interfaces  
   2.1.5 Communications Interfaces  
   2.1.6 Memory Constraints  
   2.1.7 Operations  
   2.1.8 Site Adaptation Requirements  
   2.2 Product Functions  
   2.3 User Characteristics  
   2.4 General Constraints  
   2.5 Assumptions and Dependencies  
   2.6 Apportioning of Requirements  
3. **Specific Requirements**  
   3.1 External Interface Requirements  
   3.1.1 User Interfaces  
   3.1.2 Hardware Interfaces  
   3.1.3 Software Interfaces  
   3.1.4 Communications Interfaces  
   3.2 Functional Requirements  
   3.3 Performance Requirements  
   3.4 Logical Database Requirements  
   3.5 Design Constraints  
   3.5.1 Standards Compliance  
   3.6 Software System Attributes  
   3.6.1 Reliability  
   3.6.2 Availability  
   3.6.3 Security  
   3.6.4 Maintainability  
   3.6.5 Portability  
4. **References**

---

### **Introduction**

#### **1.1 Purpose**
The purpose of this Software Requirement Specification (SRS) document is to define the functional and non-functional requirements for the development of a mobile application tailored for individuals with aphasia. This application, "Apphasia," will enable users to express themselves effectively and efficiently, addressing their specific communication needs in a Turkish-language environment. The document serves as a guideline for stakeholders involved in the design, development, and deployment of the application, ensuring a clear understanding of the project objectives.

#### **1.2 Scope**
The software product to be developed is a mobile application for individuals with aphasia, named "Apphasia." This application is designed to enable users to express themselves through a user-friendly interface featuring pre-configured phrases, images, and gestures. It allows customization of frequently used expressions, ensuring faster and more effective communication. Additionally, it provides features for managing user profiles and preferences.

The primary goal of this application is to address the communication challenges faced by Turkish-speaking aphasia patients, empowering them to convey their needs, emotions, and thoughts independently.  

This scope aligns with the broader objective of creating accessible and practical assistive technology solutions for individuals with speech impairments, ensuring consistency with any higher-level project requirements or specifications. The application aims to provide an intuitive and reliable communication tool, particularly beneficial in environments with limited or no internet connectivity.

#### **1.3 Definitions, Acronyms, and Abbreviations**
This section provides the definitions of terms, acronyms, and abbreviations used within this SRS document to ensure clarity and proper interpretation.  

- **Aphasia**: A language disorder caused by brain damage that affects a person's ability to communicate.  
- **Offline Mode**: The capability of the application to function without requiring an active internet connection.  

#### **1.4 References**
1. "Aphasia and Communication Disorders: An Overview," National Institute on Deafness and Other Communication Disorders (NIDCD), 2022. Available: [https://www.nidcd.nih.gov/](https://www.nidcd.nih.gov).
2. "ISO/IEC 25010:2011 - Systems and Software Quality Requirements and Evaluation (SQuaRE)," International Organization for Standardization (ISO), March 2011. Available: [https://www.iso.org/](https://www.iso.org).
3. "User Experience Design for Accessibility: Best Practices," Interaction Design Foundation, 2021. Available: [https://www.interaction-design.org/](https://www.interaction-design.org).
4. "Existing Aphasia Communication Tools - Comparative Analysis," Aphasia Access Organization, 2020. Available: [https://www.aphasiaaccess.org/](https://www.aphasiaaccess.org).
5. "Android Accessibility Features: Development Guidelines," Google Developers, 2023. Available: [https://developer.android.com/](https://developer.android.com).

#### **1.5 Overview**
This SRS document provides a comprehensive outline of the requirements and constraints for the project.  
- **Section 1** introduces the purpose, scope, and key definitions relevant to the project.  
- **Section 2** provides an overview of the broader context and background of the software product.  
- **Section 3** details the precise functionalities and constraints of the application, including all necessary specifications for software development.  
- **Section 4** lists references and appendices, including supporting materials and additional references for further clarification.

#### **1.6 Version History**

| **Version No** | **Description of Change**         | **Date**      |
|-----------------|-----------------------------------|---------------|
| 1.0             | Initial Release                  | 15.10.2024    |
| 1.1             | Adding Mockups and Related Diagrams | 30.10.2024    |
| 1.2             | Revision                         | 01.12.2024    |
| 1.3             | Control                          | 02.12.2024    |

---

### **Overall (General) Description**

#### **2.1 Product Perspective**
The "Apphasia" mobile application is a standalone product, fully self-contained and designed specifically for individuals with aphasia to facilitate their communication needs in a Turkish-language environment. The application is independent and does not rely on any external systems, ensuring its utility even in offline scenarios. However, its design incorporates accessibility and user experience principles.

##### **2.1.1 System Interfaces**
The application does not require integration with external systems but can export user data for backups if desired by the user.

##### **2.1.2 User Interfaces**
- **Logical Characteristics**:
  - The interface is structured to support users with limited technical skills.
  - Includes a highly visual layout with customizable sets of pre-configured phrases, images, and gestures.
  - Large, clear buttons and icons for improved usability.
  - Support for left-handed users with customizable layout options.

- **Usability Considerations**:
  - Accessible navigation with voice output in Turkish for textual elements.
  - Simple navigation paths ensuring ease of use for individuals with cognitive or motor impairments.

##### **2.1.3 Hardware Interfaces**
The application supports Android and iOS devices and requires basic hardware capabilities such as touchscreen, microphone, and speakers for effective interaction.

##### **2.1.4 Software Interfaces**
The application does not rely on third-party software libraries or external frameworks. Instead, it utilizes the built-in accessibility features provided by Android and iOS platforms to enhance usability for individuals with aphasia.

- **Android Accessibility Suite**:
  - Features: Voice feedback (TalkBack), magnification gestures, customizable text size.
  - Purpose: Ensures users with speech impairments can navigate and use the application efficiently.

- **iOS Accessibility Framework**:
  - Features: VoiceOver, dynamic text resizing, switch control.
  - Purpose: Enhances usability for individuals with limited communication capabilities.

##### **2.1.5 Communications Interfaces**
The application operates offline by default, ensuring continuous functionality without an active internet connection. Certain optional features, such as data sharing, updates, and backups, require network connectivity. Supported protocols include:
- **Wi-Fi**: High-speed data exchange when connected to a wireless network.
- **Mobile Data**: On-the-go synchronization and updates, ensuring users maintain data consistency without Wi-Fi.

##### **2.1.6 Memory Constraints**
The application is optimized to run efficiently on devices with limited resources, ensuring compatibility with older or lower-spec devices:
- **Primary Memory (RAM)**: Requires less than 150 MB of RAM during operation.
- **Secondary Memory (Storage)**: The app's installation footprint is under 50 MB.

##### **2.1.7 Operations**
The application is designed to function in user-initiated mode with the following key operations:
- **Interactive Operations**: Users engage directly with the application by selecting pre-configured phrases or accessing voice output through simple interactions.
- **Backup and Recovery**: Local handling of backups to save and restore profiles, customizations, and preferences without relying on cloud services.

##### **2.1.8 Site Adaptation Requirements**
The application allows customization based on regional and cultural preferences, including:
- **Dialects**: Support for regional variations in Turkish.
- **Culturally Relevant Symbols**: Images and gestures tailored to local norms.

---

#### **2.2 Product Functions**
This subsection outlines the major functionalities of the mobile application for individuals with aphasia:

1. **User Registration and Authentication**:
   - Secure user registration with Apple or Google accounts.
   - Enables personalized access and features tailored to user needs.

2. **Login**:
   - Authentication using Apple or Google accounts to access personalized features.

3. **Customizable Emoticon Library**:
   - Users can add and delete images in their daily routine to improve comprehension.

4. **Phrase Selection and Communication**:
   - Library of pre-configured phrases organized by communication categories.
   - Displays selected phrases in a large, readable format.

5. **Offline Functionality**:
   - Designed for operation without an internet connection.

6. **Accessibility Features**:
   - Left-handed navigation and simplified controls for users with physical or cognitive limitations.

7. **Exercise Management**:
   - Exercises organized by difficulty level to develop communication skills (e.g., matching pictures).

8. **Routine Scheduling**:
   - Creation of daily routines with reminders for therapy exercises and activities.

9. **Drawing and Symbol-Based Communication**:
   - Drawing interface for creating visual representations or symbols.

---

#### **2.3 User Characteristics**
The primary users of the mobile application are individuals with aphasia. Their characteristics include:

- **Diverse Educational Backgrounds**:
  - Users range from primary to higher education levels.
  - The application is designed to be intuitive regardless of educational background.

- **Cognitive and Physical Challenges**:
  - Users may face difficulty understanding complex instructions or have limited dexterity.
  - The interface is straightforward and adaptive.

- **Minimal Technical Expertise**:
  - Most users are expected to have little familiarity with advanced technology.
  - The application must provide simple and easy navigation.

---

#### **2.4 General Constraints**
The development of the application is subject to the following constraints:

1. **Simplicity and Usability**:
   - Designed as a standalone mobile and tablet application for individuals with aphasia.
   - Emphasizes simplicity and ease of use.

2. **Data Encryption**:
   - Sensitive user data must be encrypted during transmission via HTTPS protocols.

3. **Hardware Optimization**:
   - Compatible with low-cost devices (2GB RAM, 16GB storage).

4. **Language Support**:
   - Turkish is the default language, with an emphasis on regional dialects.

5. **User Interaction Capacity**:
   - The system must handle up to 5000 interactions per hour.

6. **Offline Storage**:
   - Designed for offline use, with optional shared data stored securely for 24 hours.

7. **Content Types**:
   - Includes predefined phrases and symbols with potential for user customization.

8. **Accessibility**:
   - Controls optimized for users with limited dexterity, including left-handed usability.

---

#### **2.5 Assumptions and Dependencies**
The application’s requirements depend on the following assumptions:

1. **Operating System Support**:
   - Android (8.0 and above) and iOS (13 and above).

2. **Device Specifications**:
   - Minimum hardware capabilities: 2GB RAM, 16GB storage, and touchscreen.

3. **Language Focus**:
   - Turkish is the primary language supported.

4. **Third-Party Tools and Libraries**:
   - Availability of frameworks or changes in licensing could impact development.

5. **Target Demographics**:
   - Designed primarily for individuals with aphasia.

---

#### **2.6 Apportioning of Requirements**
The following features are not critical for the initial release but may be considered for future versions:
- **Integration with Wearables**:
  - Supporting devices like smartwatches for quick phrase access.

---

### **Specific Requirements**

#### **3.1 External Interface Requirements**

##### **3.1.1 User Interfaces**
This section describes the user interfaces of the mobile application for individuals with aphasia, detailing the purpose and functionality of each page. The design focuses on accessibility, simplicity, and ease of navigation, ensuring a seamless experience for users with communication difficulties.

- **Landing Page**:  
  - **Description**: Serves as the entry point of the application. Welcomes users and provides access to registration and login features.  
  - **Design**: User-friendly layout with large buttons and text for easy navigation. Emphasizes registration for first-time users.  
  - **Mockup**: Includes Image 1.  

- **User Page**:  
  - **Description**: Displays personalized user information such as name and profile photo. Allows updates to personal details.  
  - **Design**: Includes options to add profile photos.  
  - **Mockup**: Includes Image 2.  

- **Main Page**:  
  - **Description**: Acts as the central hub, providing access to core features (e.g., Patient Routine, Drawing, and Exercises).  
  - **Design**: Simple navigation paths with buttons to access key functionalities.  
  - **Mockup**: Includes Image 3.  

- **Patient’s Routine Page**:  
  - **Description**: Helps users manage daily activities with icons and descriptions. Tasks marked as completed turn green.  
  - **Design**: Focus on visual representation for ease of comprehension.  
  - **Mockup**: Includes Image 4.  

- **Add/Delete Page**:  
  - **Description**: Enables users to manage routine activities by adding or deleting tasks. Includes clear prompts and confirmation dialogs.  
  - **Mockup**: Includes Image 5.  

- **Drawing Page**:  
  - **Description**: Provides an interactive space for visual communication. Includes tools like color selection, brushes, and erasers.  
  - **Mockup**: Includes Image 6.  

- **Exercise Page**:  
  - **Description**: Offers personalized activities to develop communication skills. Includes feedback and progress tracking.  
  - **Mockup**: Includes Image 7.  

- **Picture Matching Exercise Page**:  
  - **Description**: Features a game to improve memory and hand functionality.  
  - **Design**: Interactive layout with immediate feedback on performance.  
  - **Mockup**: Includes Image 8.

---

##### **3.1.2 Hardware Interfaces**
The application interacts with the device's hardware components such as touchscreen, microphone, and speakers, ensuring compatibility with a wide range of mobile devices, including smartphones and tablets.

##### **3.1.3 Software Interfaces**
The software interfaces support integration with the operating system (iOS/Android) and optional external APIs, such as cloud storage for backups.

##### **3.1.4 Communications Interfaces**
The application primarily operates offline but supports the following for optional features:
- **Wi-Fi**: For high-speed data exchange.  
- **Mobile Data**: Enables synchronization and updates without relying on Wi-Fi.

---

#### **3.2 Functional Requirements**

![image](https://github.com/user-attachments/assets/becae6d4-af0b-4e23-a328-910d3d49411c)

![image](https://github.com/user-attachments/assets/804eb9b0-05f4-455e-b192-300a8c604bb8)

![image](https://github.com/user-attachments/assets/4fd8e8d0-ec25-4f50-96d1-b671900d09fb)


- **Landing Page**:
  - Displays options to log in with Apple or Google accounts.
  - Provides a welcoming interface with clear navigation.

- **User Page**:
  - Displays user details and profile photo.
  - Allows secure updates to personal information.

- **Main Page**:
  - Central hub with navigation to key features.
  - Ensures seamless transitions between pages.

- **Patient’s Routine Page**:
  - Lists tasks with clear visual cues.
  - Updates task status (e.g., completed tasks turn green).

- **Add/Delete Page**:
  - Supports addition and deletion of routine tasks.
  - Includes confirmation dialogs to prevent errors.

- **Drawing Page**:
  - Offers tools for creating visual symbols and drawings.
  - Allows saving or clearing the canvas.

- **Exercise Page**:
  - Includes interactive exercises with feedback.
  - Tracks user progress to encourage consistent engagement.

- **Picture Matching Exercise Page**:
  - Provides a game-like interface to improve memory and motor skills.
  - Displays feedback on completion.

---

#### **3.3 Performance Requirements**

- **Static Numerical Requirements**:
  - Supports up to 5000 user interactions per hour.
  - Operates on devices with at least 2GB RAM and 16GB storage.

- **Dynamic Numerical Requirements**:
  - Response Time: 95% of user actions receive a response within 500 milliseconds.
  - Data Updates: Complete within 2 seconds.
  - Offline Operations: Fully functional for up to 30 days after installation.
  - Synchronization: Backup and synchronization complete within 10 seconds.

---

#### **3.4 Logical Database Requirements**
- **Data Types**:
  - Pre-configured phrases categorized by scenarios.
  - User-customized phrases with images/icons.
  - User profiles including personal details and preferences.

- **Integrity Constraints**:
  - Unique identifiers for phrases.
  - Validation checks for profile updates.

- **Data Retention**:
  - User data retained locally on the device indefinitely.
  - Cloud backups automatically deleted after 24 hours.

---

#### **3.5 Design Constraints**

- **Standards Compliance**:
  - Adheres to ISO/IEC 25010 standards for software quality.
  - Uses encrypted HTTPS protocols for optional backups.

---

#### **3.6 Software System Attributes**

##### **3.6.1 Reliability**
- Maintains 99.9% uptime during offline usage.
- Recovery mechanisms ensure no data loss during unexpected shutdowns.

##### **3.6.2 Availability**
- Available 24/7, even offline.

##### **3.6.3 Security**
- Sensitive data encrypted using AES-256 encryption.
- Unauthorized access prevented with secure authentication.

##### **3.6.4 Maintainability**
- Modular codebase for easier maintenance and updates.
- Includes error logs for debugging.

##### **3.6.5 Portability**
- Designed using portable programming languages.

---

#### **4. References**
1. "Graduation Projects," SENG, Çankaya University. [[Available Online](https://seng.cankaya.edu.tr/graduation-projects)](https://seng.cankaya.edu.tr/graduation-projects).
2. "Aphasia and Communication Disorders: An Overview," National Institute on Deafness and Other Communication Disorders (NIDCD), 2022. [[Available Online](https://www.nidcd.nih.gov/)](https://www.nidcd.nih.gov).
3. "ISO/IEC 25010:2011 - Systems and Software Quality Requirements and Evaluation (SQuaRE)," International Organization for Standardization, March 2011. [[Available Online](https://www.iso.org/)](https://www.iso.org).
4. "User Experience Design for Accessibility: Best Practices," Interaction Design Foundation, 2021. [[Available Online](https://www.interaction-design.org/)](https://www.interaction-design.org).
5. "Android Accessibility Features: Development Guidelines," Google Developers, 2023. [[Available Online](https://developer.android.com/)](https://developer.android.com).


## Table of Contents

- [1. INTRODUCTION](#1-introduction)
   - [1.1 Purpose](#11-purpose)
   - [1.2 Scope of Project](#12-scope-of-project)
   - [1.3 Glossary](#13-glossary)
   - [1.4 References](#14-references)
   - [1.5 Overview of the Document](#15-overview-of-the-document)
- [2. OVERALL DESCRIPTION](#2-overall-description)
- [3. REQUIREMENTS SPECIFICATION](#3-requirements-specification)
   - [3.1 External Interface Requirements](#31-external-interface-requirements)
      - [3.1.1. User interfaces](#311-user-interfaces)
      - [3.1.2. Hardware interfaces](#312-hardware-interfaces)
      - [3.1.3. Software interfaces](#313-software-interfaces)
      - [3.1.4. Communications interfaces](#314-communications-interfaces)
   - [3.2 Functional Requirements](#32-functional-requirements)
      - [3.2.1. User Registration and Login Use Case](#321-user-registration-and-login-use-case)
      - [3.2.2. The Menu Use Case for Employer and Job Seeker](#322-the-menu-use-case-for-employer-and-job-seeker)
      - [3.2.3. AI Job Matching System Use Case](#323-ai-job-matching-system-use-case)
      - [3.2.4. Profile Management Use Case](#324-profile-management-use-case)
   - [3.3 Performance Requirement](#33-performance-requirement)
   - [3.4 Software System attributes](#34-software-system-attributes)
   - [3.5 Safety Requirement](#35-safety-requirement)
- [4. REFERENCES](#4-references)

## 1. INTRODUCTION

### 1.1 Purpose
The purpose of this document is to provide a comprehensive specification for the Job Application
and Matching Platform. This platform is designed to facilitate seamless interaction between job
seekers and employers by leveraging AI-powered job recommendations and an intuitive user
interface. This document outlines the system's requirements, functionalities, and design, serving as
a reference for developers, stakeholders, and end-users.
### 1.2 Scope of Project
The Job Application and Matching Platform aims to simplify the hiring process by connecting job
seekers with potential employers through intelligent recommendations. The system will include
features such as user registration, profile management, job searches, AI-based matching,
messaging, and interview scheduling. The platform will cater to two primary user groups: job
seekers and employers. It is intended to enhance efficiency in the recruitment process while
ensuring a user-friendly experience.

### 1.3 Glossary
| **Term**              | **Definition**                                                                 |
|------------------------|------------------------------------------------------------------------------|
| **Job Seeker**         | An individual searching for job opportunities through the platform.          |
| **Employer**           | A company or individual seeking candidates for job positions via the platform. |
| **AI Matching**        | Artificial intelligence algorithms used to recommend suitable jobs or candidates. |
| **Dashboard**          | A user-specific interface displaying relevant information and tools.         |
| **Profile Management** | The process of creating, updating, or managing user details within the system. |
| **KVKK/GDPR**          | Data privacy regulations ensuring user data protection and rights.           |
### 1.4 References

- **GDPR**: General Data Protection Regulation (EU) 2016/679.
- **KVKK**: Kişisel Verilerin Korunması Kanunu (Turkish Personal Data Protection Law).


### 1.5 Overview of the Document
This document is divided into four main sections:
1. **Introduction**: Provides an overview of the platform, including its purpose, scope, and
    related definitions.
2. **Overall Description**: Details the platform's architecture, methodology, and user
    characteristics.
3. **Requirements Specification**: Specifies functional, non-functional, and system interface
    requirements.
4. **References**: Lists resources and documents referenced in the development of this
    specification.

## 2. OVERALL DESCRIPTION

### 2.1 Product Perspective

The Job Application and Matching Platform is designed as a web-based system to enhance the
recruitment process for both job seekers and employers. The platform incorporates AI algorithms to
offer personalized job recommendations and candidate matches based on user profiles, preferences,
and activity history.

The platform is divided into several modular components, including user registration, profile
management, AI-based job matching, a messaging system, and an interview scheduling tool. Each
component is interlinked to create a cohesive user experience while maintaining flexibility for
future enhancements.

#### 2.1.1 System Context

The platform operates as a standalone web application accessible via modern web browsers. The
system integrates with:

- **Third-party APIs** for email verification, notifications, and data enrichment.
- **AI algorithms** that analyze job seeker and employer data to provide intelligent matching.
- **Secure database systems** for storing user profiles, job postings, and activity logs.

#### 2.1.2 System Boundaries

The system will not manage payment processing or third-party background checks. Such
functionalities will require external integration in future versions.

#### 2.1.3 Development Methodology

The project will follow the **Scrum Agile Development Methodology** [[1]](https://www.inflectra.com/Solutions/Methodologies/Scrum.aspx#:~:text=Scrum%20is%20a%20lightweight%20software,rather%20than%20documentation%20and%20prediction.), enabling iterative
development and continuous feedback. Key features of this methodology include:

- **Sprints:** Dividing the development cycle into 2-3 week increments.
- **Daily Standups:** Regular team updates to address blockers.


- **Incremental Deliverables:** Delivering functional parts of the system for early validation by stakeholders.

### 2.2 User Characteristics

The platform is designed for two primary user groups:

#### 2.2.1 Job Seekers

- **Characteristics:**
    - Typically individuals with varied skill levels in using online tools.
    - May include students, professionals, and individuals seeking career changes.
- **Requirements:**
    - Intuitive interface for creating and updating profiles.
    - Easy-to-use search and filtering options for job recommendations.
    - Real-time messaging with employers.

#### 2.2.2 Employers

- **Characteristics:**
    - Individuals or HR representatives from companies of various sizes.
    - Familiarity with digital tools but may vary in technical expertise.
- **Requirements:**
    - Tools for creating and managing job advertisements.
    - Efficient access to the resume pool and candidate profiles.
    - Scheduling features for interviews and candidate tracking.

#### 2.2.3 Administrators

- **Characteristics:**
    - System administrators managing the platform's operations.
    - Technically skilled in troubleshooting, managing servers, and maintaining data
       integrity.
- **Requirements:**
    - Access to system logs and analytics.
    - Tools to manage user accounts and permissions.

### 2.3 Operating Environment

- **Client-Side Environment:**
    - Users will access the platform using modern web browsers on desktops, tablets, or
       mobile devices.
    - Supported browsers include Google Chrome, Mozilla Firefox, Microsoft Edge, and
       Safari.
- **Server-Side Environment:**
    - The platform will run on a cloud-based infrastructure, using Linux servers for
       hosting.
    - The system will utilize PostgreSQL for data storage and Java Spring Boot for
       backend services.


### 2.4 Design and Constraints

- **Design Goals:**
    - Ensure seamless navigation and responsiveness across devices.
    - Enable scalable architecture to accommodate growth in user base.
- **Constraints:**
    - Initial deployment will support only Turkish and English languages.
    - AI-based recommendations will be limited to analyzing 2,000-4,000 user profiles
       during the initial phase.
    - Security protocols must comply with GDPR and KVKK standards.

### 2.5 Assumptions and Dependencies

- Users will have stable internet access to use the platform.
- Job seekers and employers are expected to provide accurate and up-to-date profile
    information.
- The recommendation system's efficiency depends on the quality and quantity of the data
    provided by users.

## 3. REQUIREMENTS SPECIFICATION

### 3.1 External Interface Requirements
This section outlines the required interfaces for the system to function effectively. The interfaces
include user, hardware, software, and communication requirements, ensuring the system integrates
smoothly into its operational environment.

#### 3.1.1. User interfaces
The platform will provide a web-based user interface designed for both job seekers and employers. The key features of the user interface include:
- **Responsive Design:** The UI will adapt to different screen sizes, including desktops, tablets, and mobile
devices, ensuring accessibility across various devices.
- **Login and Registration Forms:** Clear and simple forms for users to register, log in, or recover their
credentials.
- **Dashboard:** Personalized dashboards for job seekers and employers to access their respective functionalities.
- **Interactive Components:** Features such as job search filters, AI-suggested matches, and a messaging
system will utilize intuitive and interactive UI elements.
- **Multi-language Support:** The interface will support English and Turkish languages initially, with potential for expansion based on user needs.

#### 3.1.2. Hardware interfaces
The platform requires standard hardware setups for both end users and the hosting environment:
- **End User Devices:** The system is optimized for devices capable of running modern web browsers, including
PCs, laptops, tablets, and smartphones.
- **Server Requirements:** The backend servers must support Java Spring Boot applications and PostgreSQL databases, with recommended minimum hardware specifications:

<ins>**Hardware Requirements**</ins>
- **Processor (CPU):**
A dual-core processor (for example, Intel Core i3 or AMD Ryzen 3) or better.
- **Memory (RAM):**
Minimum 4 GB RAM.
8 GB RAM is recommended for better performance, especially when using multiple tabs.
- **Storage:**
Minimum 2 GB free space for local storage (for browser cache and temporary files).
- **Screen Resolution:**
Minimum 1280x720 (HD) screen resolution.
1920x1080 (Full HD) is recommended for a better user experience.
- **Graphics Card:**
The built-in graphics card is sufficient (for example, Intel HD Graphics).

#### 3.1.3. Software interfaces
The software interfaces include:
- **Operating System:** The system is compatible with Linux and Windows environments for server
deployment.
- **Browser Compatibility:** The platform supports Google Chrome, Mozilla Firefox, Microsoft Edge,
and Safari. Other browsers may work but are not officially supported.
- **Third-Party Libraries:** Integration with libraries and APIs such as Material-UI for front-end design, ElasticSearch for search functionality, and AI algorithms via Python Sklearn.
- **Email Services:** Integration with third-party email services like Gmail or AWS SES for email
verification and notifications.

#### 3.1.4. Communications interfaces
Communication between the platform's components and external systems will follow standard
protocols to ensure reliability and security:
- **API Communication:** RESTful APIs will be used for all system interactions, with endpoints
secured using OAuth 2.0.
- **Database Communication:** PostgreSQL will serve as the database system, communicating with the
backend via JDBC.
- **Message Notifications:** A notification system will utilize WebSocket for real-time updates.
- **Security Protocols:** All communications will use HTTPS, with data encrypted using TLS 1.2 or higher.

### 3.2 Functional Requirements
#### 3.2.1. User Registration and Login Use Case
**Use Case:**
- Login
- Login as Employer
- Authenticate User Details
- Create/Update Profile
- Register
- Enter Password/ Email
- Mail Verification
- Confirm Register
- Update User Database

**Diagram:**
![usecase1](https://github.com/user-attachments/assets/4e698527-3731-4382-9b48-cbb1903baaab)

<ins>**Brief Description:**</ins>

In User Registration and Login diagram explains the steps of employer and jobseekers’
registration, login and create profile operations. Users can use the following functions: Email
and password authentication, Mail verification, and Profile creation/update.

<ins>**Initial Step by Step Description:**</ins>

User Registration
1. A user (either a job seeker or an employer) accesses the registration page.
2. The user inputs their email address and password.
3. The system sends a verification email to the provided email address.  
    3.1. If user does not click on the verification link to confirm their email user should re-
    register.
4. After confirming, the user proceeds to create or update their profile with additional
details.
5. The system saves the user's details in the database.

User Login
1. User accesses the login page or login as employer page.
2. The user inputs their email and password to log in.
3. The system verifies the credentials against the database.  
    3.1. If the credentials are valid, access is granted.  
    3.2. If the user logs in as an employer, they are directed to a specific interface.  
    3.3. If the user logs in as a job seeker, they are directed to a different interface.  

#### 3.2.2. The Menu Use Case for Employer and Job Seeker

**Use Case:**
- Manage Profile
- View Chat and Schedule Appointment
- View Blog Page
- Create Blog
- Search Jobs
- Manage Messages and Notifications
- View Jobs
- Manage Interviews
- View Resume Pool
- Manage Advertisement

**Diagram:**
![usecase2](https://github.com/user-attachments/assets/6788098d-cdb8-451a-9d13-f7883697be6b)

<ins>**Brief Description:**</ins>

The Menu diagram represents the functionalities of how users (either a job seeker or an employer)
can manage profiles and use features like job search, resume management, blogs, manage
interviews, view resume pool, manage job advertisements and notifications.

<ins>**Initial Step by Step Description:**</ins>

Job Seeker

1. A job seeker accesses the menu page.  
    1.1. Job seekers can create, update, or delete their profiles through the menu.  
    1.2. Job seekers search for jobs based on specific criteria or review detailed job descriptions of
    potential positions.  
    1.3. Job seekers can see their applications, reviewed and saved advertisements.  
    1.4. Job seekers can reach scheduled and managed interviews with employers.  
    1.5. Job seekers can chat with employers and schedule appointments for interviews or discussions.  
    1.6. Job seekers can access the blog page for industry news or tips, written by employers.

Employer
1. An employer accesses the menu page  
    1.1 Employers create or update company profiles to showcase their brand and opportunities.  
    1.2. Employers can browse a database of resumes to find suitable candidates.  
    1.3. Employers create and manage advertisements for job openings.  
    1.4. Employers contribute blogs to engage job seekers or share insights.  
    1.5 Employers chat with job seekers and schedule discussions or interviews.  

#### 3.2.3. AI Job Matching System Use Case

**Use Case:**
- Search Job
- Review Job Suggestions
- Apply for a Job
- Save Application
- Manage Advertisement
- Post Job Advertisement
- View Job Advertisement
- Edit Job Advertisement
- Review Incoming Applications
- Review Candidate Suggestions
- Search Resume Pool
- Filter Suitable Candidates
- Track Candidates
- Make an Offer
- Set Candidates
- Reject
- Rejected Ones Undo
- View my offers
- Set Alarm
- Match Candidates/Jobs

**Diagram:**
![usecase3](https://github.com/user-attachments/assets/1953cdc6-4b4a-4c98-8724-a386dbc54f40)

<ins>**Brief Description:**</ins>

AI job matching system diagram outlines the interaction between job seekers, employers, and an
The AI system facilitates automated matching between candidates and jobs based on profiles,
applications, and advertisements. Job seekers focus on finding and applying for jobs, while
employers manage advertisements, review applications, and offer jobs to selected candidates.

<ins>**Initial Step by Step Description:**</ins>

Job Seeker

1. The job seeker initiates a job search by entering their preferences.
2. The AI system generates a list of suggested jobs based on the job seeker's profile, preferences,
    and skills.
3. The job seeker selects a job from the suggestions and submits their application to the employer
    via the system.
4. The job seeker can save an application for later reference if they want to finalize or track it in
    the future.


Employer

1. The employer creates and posts a job advertisement specifying job title, description, skills, and
    qualifications.
2. The employer can edit, update, or delete the job advertisements if needed.
3. Employers can search the resume pool to identify suitable candidates using filters.  
    3.1. The AI system filters and displays a list of the most relevant candidates based on the job
       requirements.  
    3.2. Employers can track candidates they are interested in or wish to consider further.
4. Employers review job applications submitted by job seekers and evaluated the suitability of
    candidates which filtered by AI system.  
    4.1.The employer can make a job offer to a selected candidate or reject unsuitable applications.  
    4.2.The employer can undo a rejection from the list of rejected candidates.

AI System

1. The AI system analyses job seeker profiles and matches them with job advertisements using
    algorithms that consider skills, experience, and preferences.
2. The AI generates a ranked list of suggested candidates for employers based on job
    requirements.
3. The AI produces a ranked list of job recommendations for job seekers based on their profiles
    and preferences.
4. The AI system filters the job seekers based on the selected features by employers.
5. The AI system uses feedback to refine its matching algorithms.

#### 3.2.4. Profile Management Use Case

**Use Case:**
- Manage Profile
- View Help Page
- View Account Detail
- Edit Profile
- Edit Account Information
- Change Email
- Change Password
- Set Up Email Notifications
- Delete or Freeze Account
- Logout

**Diagram:**
![usecase4](https://github.com/user-attachments/assets/327f6ae3-37b6-4947-bae9-8c1e4d48e0b0)

<ins>**Brief Description:**</ins>

Profile Management System Diagram represents the functionalities for two primary actors: Job
Seeker and Employer. The system enables users to manage their profiles, view account details, edit
profile settings, and perform other account-related operations such as logging out or setting up
email notifications.

<ins>**Initial Step by Step Description:**</ins>

1. A user (either a job seeker or an employer) accesses the menu page.  
2. User selects the manage profile option.    
   2.1. User can select Edit Profile for options to edit account information, change email, set up  
        email notifications or change password.  
   2.2. User can see account details.    
   2.3. User can select View Help Page for help.    
   2.4. If user selects Delete or Freeze Account, and if the user confirms, the account is either  
        deleted or frozen as per the selection.    
   2.5. If user selects Logout, the system ends the user session and redirects them to the login  
        page.


### 3.3 Performance Requirement

This section defines the performance requirements that the system must meet to ensure a seamless
and efficient user experience.

#### 3.3.1 System Response Time

- **Search Operations:**
    o Job searches using filters and AI recommendations must return results within **1-2
       seconds**.
- **Page Transitions:**
    o Navigating between pages, such as "Job Matches" or "Messages," must be completed
       within **1 second**.
- **Messaging Feature:**
    o Real-time messaging should deliver and display messages within **500 milliseconds**.

#### 3.3.2 Scalability

- **Concurrent Users:**
    o The system must support up to **500 simultaneous users**.
- **Data Storage:**
    o The system must be optimized to handle **5,000 job postings** and **10,000 user
       profiles**.
- **System Expansion:**
    o The system should be expandable both horizontally (adding servers) and vertically
       (increasing existing server resources) to accommodate user growth.

#### 3.3.3 Availability

- **Uptime:**
    o The system must maintain **99% uptime**, allowing a maximum of **7 hours of
       downtime** per month.


#### 3.3.4 Load Management

- **Load Capacity:**
    o The system must process up to **100 job searches per minute** and **50 simultaneous
       chat connections** without interruptions.
- **Profile Updates and Operations:**
    o Profile updates or job posting operations should not exceed **5 seconds**.

#### 3.3.5 Error Handling and Recovery

- **Failure Recovery:**
    o In the event of a system crash, services must be restored within **2 minutes**.
- **Session Management:**
    o User sessions should remain active for **15 minutes** of inactivity and resume within **2
       seconds** when the user performs an action.

#### 3.3.6 AI Matching Efficiency

- **Processing Time:**
    o The AI-powered job matching system should provide recommendations within **3
       seconds**.
- **Training Data Capacity:**
    o The AI algorithm should be trainable with **2,000 to 4,000 user profiles**.

#### 3.3.7 Resource Utilization

- **Server Resource Usage:**
    o CPU usage should not exceed **70%** under normal operations and **85%** under peak
       load.
    o Memory usage should remain stable at **75%**.

### 3.4 Software System attributes

This section defines the general characteristics that a software system should have. The system must
be efficient, reliable, and sustainable to meet the needs of its users.

#### 3.4.1 Portability

- The system should function seamlessly on various web browsers (e.g., Google Chrome,
    Mozilla Firefox, Microsoft Edge).
- On the server side, the system must be capable of running on both Windows and Linux
    operating systems.
- It should operate without requiring additional software installation on user devices; only an
    internet connection and a web browser are sufficient.


#### 3.4.2 Performance

- The system must be designed to support up to **500 simultaneous users**.
- Database queries (e.g., job searches, profile matches) should be completed within **2 seconds**.
- The messaging system should deliver messages within **500 milliseconds**.

#### 3.4.3 Usability

- The user interface must be intuitive and easy to use for users of all skill levels.
- A functional and accessible design should be provided equally for both mobile devices and
    desktop computers.
- Menus, features, and operations should be easily accessible through a user-friendly
    navigation system.

#### 3.4.4 Adaptability

- The system should be scalable to accommodate a growing user base or the addition of new
    features.
- New functionalities must be integrated without disrupting the existing system.
- It should be adaptable to local markets or different language requirements (initially
    supporting Turkish and English).

#### 3.4.5 Reliability

- The system must guarantee **99% uptime** and avoid downtime except for scheduled
    maintenance.
- Errors and issues should be minimized, and any occurring problems should be resolved
    automatically without disrupting the user experience.

#### 3.4.6 Security

- User data must be safeguarded using encryption protocols (e.g., HTTPS and TLS 1.2 or
    higher).
- Database access should be restricted to authorized users only.
- Strong password policies and two-factor authentication should be implemented for user
    accounts.

#### 3.4.7 Scalability

- The system must support horizontal scaling (adding servers) and vertical scaling (upgrading
    hardware) to accommodate increases in user base.
- The database should effectively manage up to **10,000 user profiles** and **5,000 job postings**.

#### 3.4.8 Maintainability

- The codebase should be well-organized and interpretable to facilitate future maintenance and
    updates.
- A version control system (e.g., Git) must be utilized to track and manage code changes.
- Issues should be quickly identified and resolved through logging and error reporting
    systems.

### 3.5 Safety Requirement

This section defines the precautions and security requirements necessary to ensure the safe usage of
the system.

#### 3.5.1 Data Security

- All user data (e.g., passwords, email addresses, profile information) must be encrypted while
    stored in the database.
- Data transmission must use secure encryption protocols, such as TLS 1.2 or higher.
- To prevent unauthorized access, optional two-factor authentication (2FA) should be offered
    for user accounts.

#### 3.5.2 System Access Control

- Only authorized users should have access to specific data or system functionalities.
- Administrative privileges must be restricted to users responsible for critical system changes.
- User sessions should automatically terminate after **15 minutes** of inactivity.

#### 3.5.3 Data Backup

- All user data and job-related information must be backed up daily and securely stored for a
    minimum of **30 days**.
- In case of data loss, the system should be restored from backups within a maximum of **2
    hours**.

#### 3.5.4 Software Errors and Recovery

- In case of a software crash, the system should automatically restart after analyzing error
    logs.
- Users should be informed of system status with a notification and allowed to continue their
    operations seamlessly.
- Temporary storage should be used to prevent data loss during faulty operations.

#### 3.5.5 User Privacy

- User data must not be shared with third parties without explicit consent.
- Users must have the ability to view, edit, or delete their account information (compliance
    with GDPR/KVKK)[[2]](https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law).
- User activity should only be tracked anonymously for performance improvements and error
    detection.


#### 3.5.6 Physical Security

- Server hardware must be hosted in secure data centers that:
    - Are climate-controlled.
    - Are equipped with uninterrupted power supply (UPS) and fire suppression systems.
    - Have measures in place to prevent unauthorized physical access.

#### 3.5.7 Risk Management

- Potential security vulnerabilities should be tested regularly (e.g., through penetration
    testing), and necessary patches should be applied.
- In case of an attack (e.g., DDoS), traffic should be temporarily restricted, and a pre-defined
    crisis management plan should be implemented.
- Email verification systems (e.g., SPF, DKIM, DMARC) should be enabled to prevent
    phishing attempts.

#### 3.5.8 Emergency Plans

- In the event of a critical system failure, a static maintenance page should be activated to
    guide users.
- Backup and recovery plans must be tested regularly to ensure their functionality.

## 4. REFERENCES
* [1] "[Scrum: A Lightweight Software Development Framework.](https://www.inflectra.com/Solutions/Methodologies/Scrum.aspx#:~:text=Scrum%20is%20a%20lightweight%20software,rather%20than%20documentation%20and%20prediction.)"
* [2] [ KVKK. "Personal Data Protection Law." KVKK](https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law)

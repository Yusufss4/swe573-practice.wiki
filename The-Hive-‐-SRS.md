# Software Requirements Specification
## For **The Hive**

About the SRS,
- This template is based on IEEE 830.

Table of Contents
=================

## 1. Introduction

### 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) document is to define, in detail, the functional and non-functional requirements of The Hive platform, a community-oriented, open-source web application designed for the mutual exchange of services based on time rather than money.

This document serves as a reference for:

- Developers, who will design, implement, and maintain the platform.
- Project stakeholders, who will ensure that the product aligns with its vision of inclusivity and cooperation.
- Testers and quality engineers, who will verify that the delivered software meets the stated requirements.
- Community moderators and administrators, who will oversee system behavior and enforce community standards.

The SRS establishes a common understanding of the platform’s intended capabilities, performance expectations, and design constraints, providing a foundation for system design, implementation, and future expansion.

### 1.2 Product Scope
The Hive is a virtual public space that enables individuals to exchange services in a non-commercial, community-driven environment. Unlike profit-oriented gig platforms, The Hive emphasizes cooperation, reciprocity, and inclusivity.

Its main objectives are:
- To provide a map-based interface for posting and discovering service Offers and Needs.
- To enable semantic tagging for easy discovery and organization of activities.
- To maintain a TimeBank system where time, rather than money, serves as the unit of value.
- To support profile-based community trust, comments, and transparent histories of contribution.
- To allow users to connect, communicate, and schedule services through a simple, privacy-aware interface.

The software will be deployed as a web application with an open-source architecture. The system will use a RESTful backend (Python Django REST or Java Spring Boot) with a relational database (MySQL or PostgreSQL) and will be containerized via Docker for deployment flexibility.

The primary goals of The Hive are:
- To cultivate mutual support within local and remote communities.
- To ensure fairness through a balanced exchange of time.
- To maintain transparency and simplicity while minimizing barriers to participation.
- To promote sustainability by supporting open contribution and community moderation.

### 1.3 Definitions, Acronyms and Abbreviations

| Term             | Definition                                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| **Offer**        | A post created by a user describing a service they are willing to provide (e.g., tutoring, cooking, repairs).  |
| **Need**         | A post describing a service a user is requesting from the community.                                           |
| **Handshake**    | The process by which a requester explicitly accepts an offer to finalize an exchange.                          |
| **TimeBank**     | A virtual currency system where 1 hour of service equals 1 TimeBank hour.                                      |
| **Semantic Tag** | A keyword or concept used to categorize and describe offers/needs (e.g., *cooking*, *tutoring*).               |
| **Archive**      | A record of completed or expired offers and needs. Completed exchanges are visible on public profiles; expired items are hidden by default and are only visible to the owner and admins/moderators. |
| **Moderator**    | A user with privileges to review reports, manage comments, and handle inappropriate content.                   |
| **Admin**        | A user with full system privileges, including moderator management and tag curation.                           |
| **Docker**       | Containerization technology used for packaging and deploying the application consistently across environments. |
| **RESTful API**  | An application programming interface following the principles of Representational State Transfer (REST).       |
| **Badge**        | A non-rating recognition awarded automatically based on objective participation/activity milestones (e.g., hours contributed, exchanges completed). |
| **Capacity**     | The maximum number of participants that can be accepted for a single Offer or Need.                             |


### 1.4 References
- IEEE 830-1998 – IEEE Recommended Practice for Software Requirements Specifications.
- Django REST Framework Documentation (https://www.django-rest-framework.org/).
- Spring Boot Documentation (https://spring.io/projects/spring-boot).
- PostgreSQL Official Documentation (https://www.postgresql.org/docs/).
- WikiData Ontology for Semantic Tagging (https://www.wikidata.org/).
- Docker Documentation (https://docs.docker.com/).

### 1.5 Overview
The remainder of this document is organized as follows:
- Section 2 – Product Overview: Describes the general factors that influence the system and provides contextual information about The Hive.
- Section 3 – Requirements: Specifies detailed functional and non-functional requirements, including system behavior, constraints, and interfaces.
- Section 4 – Appendixes: Provides supporting material, such as a glossary, diagrams, and supplementary explanations to aid understanding.

## 2. Product Overview

### 2.1 Product Perspective
The Hive is a new, self-contained, open-source web platform designed to facilitate community-based service exchange through time-based reciprocity. It does not replace or extend an existing commercial system; rather, it introduces a non-monetary, trust-driven alternative to traditional gig or marketplace applications.

The platform is composed of modular subsystems connected through a RESTful backend API. At a high level, the architecture consists of:

**Frontend Web Application:**
A responsive, map-based interface that allows users to create, browse, and manage Offers and Needs, interact through messaging, and track their TimeBank balance.

**Backend Service Layer:**
Exposes RESTful endpoints for authentication, user management, offers, needs, messaging, moderation, and TimeBank transactions. Built using either Django REST Framework or Spring Boot.

**Database Layer:**
A relational database (MySQL or PostgreSQL) storing user profiles, posts, tags, transaction histories, and moderation data.

**Containerization and Deployment:**
The application is deployed using Docker, enabling consistent environment setup and portability across different hosting platforms.


ADD DIAGRAM HERE

### 2.2 Product Functions
At a high level, The Hive provides the following major functional capabilities:

**User Registration and Authentication**

- Register new users and log in via secure credentials.
- Manage profiles and TimeBank balance.

**Offers and Needs Management**

- Create, edit, extend, or archive offers and needs.
- Assign semantic tags and optional approximate location.
- Indicate availability using the integrated calendar for offers.
- Specify capacity (number of participants) for each Offer or Need.

**Handshake Mechanism**

- Allow users to send offers of help with optional short messages.
- Require explicit acceptance from the requester to finalize exchanges.

**Messaging System**

- Enable text-based communication between participants of an active exchange.

**TimeBank Accounting**

- Track contribution and consumption in hours.
- Enforce the 10-hour reciprocity limit.
 

**Map-Based Discovery**

- Visualize offers and needs geographically.
- Filter by tags, distance, or online availability.
 - Default ordering for lists and map results is by distance from the user’s set location.

**Profile and Comment System**

- Publicly display participation history, tags, and archived exchanges.
- Allow comment posting after exchange completion, moderated by content filters.
- Display user badges earned via objective milestones.

**Badges and Recognition**

- Award badges automatically when users meet objective milestones (e.g., hours contributed, exchanges completed).
- Show badges on user profiles and next to display names on Offer/Need cards.
- Recalculate badge eligibility on a scheduled job; dynamic badges may expire if criteria are no longer met.

**Admin and Moderation Tools**

- Admins manage users, moderators, tags, and reported content.
- Moderators handle content review, comment filtering, and report resolution.

**Reporting and Community Safety**

- Users can report inappropriate content or behavior.
- Moderators can review and remove reported items according to community guidelines.

**System Management**

- Archive expired offers and completed exchanges.
- Maintain transparency through publicly viewable activity histories.

**Community Forum**

- Provide a space for community-wide discussions and event announcements.
- Two tabs: Discussions and Events.

### 2.3 User Characteristics
| **User Class**   | **Description**                                                                         | **Technical Expertise**                                                | **Frequency of Use** | **Privileges**                                                               |
| ---------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------- |
| **Regular User** | General community member who posts, offers, and participates in exchanges.              | Basic computer and web navigation skills.                              | Moderate to high.    | Can create offers/needs, message, comment, and report content.               |
| **Moderator**    | Trusted user responsible for maintaining community quality and handling reports.        | Intermediate; familiar with moderation tools.                          | High.                | Can remove inappropriate content, review flagged posts, and manage comments. |
| **Admin**        | Platform operator overseeing system health, data consistency, and community governance. | Advanced; technical knowledge of system operation and data management. | Continuous.          | Full control: manage users, moderators, tags, and reports.                   |


### 2.4 Constraints

**Design and Implementation Constraints**

- The system must be web-based during the initial release.
- The backend must provide RESTful APIs.
- The application must be Dockerized for deployment.
- Database must be MySQL or PostgreSQL.
- Backend language must be Python (Django REST) or Java (Spring Boot).
- No external authentication (OAuth) or calendar synchronization.
- No accessibility or dark-mode support required in the initial version.

**Functional Constraints**

- Offers are valid for 7 days by default; users may extend or renew but not shorten.
- Each user starts with 5 TimeBank hours.
- When a user reaches a 10-hour surplus, they must create a Need to restore balance.
- Location data must be approximate only; no exact addresses are stored.
- Communication is text-only; no video or audio integration.
- Each exchange must involve a handshake for confirmation.
- Offers and Needs may specify a capacity > 1 (default 1). The system shall prevent accepting more participants than the declared capacity.
- Expired Offers/Needs shall not be displayed on public profile pages. Owners may access their own expired items in a private “Archived” view or via filters.

**Community and Governance Constraints**

- No voting or rating system is implemented.
- Comments are moderated by an automated filter.
- Community guidelines define acceptable behavior.
- Reports of inappropriate content must be reviewable by moderators.

### 2.5 Assumptions and Dependencies

**Assumptions**

- Users act in good faith and understand the community guidelines.
- Internet connectivity is stable enough for interactive map and messaging operations.
- The user community remains small in the initial phase (hundreds of active users).
- Users voluntarily provide approximate location or mark their service as remote.
- The majority of services are non-monetary and informal.

**Dependencies**

The system depends on:
- A functional mapping API (e.g., OpenStreetMap or Google Maps API) for displaying offers and needs.
- A stable Docker runtime environment for deployment.
- Relational database availability for persistent data storage.
- The system assumes availability of standard web browsers that support modern HTML5 features.

## 3. Requirements

### 3.1 Functional Requirements
The following requirements define the functional behavior of The Hive.
Each requirement is labeled FR–X for traceability and verification purposes.

**FR–1: User Registration and Authentication**

- FR–1.1 The system shall allow users to register with a unique username, email, and password.
- FR–1.2 The system shall validate email format and password complexity upon registration.
- FR–1.3 The system shall provide login and logout functionality.
- FR–1.4 The system shall encrypt all stored passwords using secure hashing.
- FR–1.5 The system shall provide session-based authentication for authorized access.

**FR–2: Profile Management**

- FR–2.1 Each user shall have a public profile displaying their semantic tags, total hours given/received, badges, archived exchanges, and comments.
- FR–2.2 The system shall display a user’s current TimeBank balance on their profile.
- FR–2.3 The profile shall show an archive of completed exchanges. Expired Offers/Needs shall be hidden by default on public profiles; the owner may optionally view expired items via a private filter.
- FR–2.4 Users shall be able to edit personal details such as display name and description.
- FR–2.5 The system shall automatically moderate user descriptions using keyword filters.

**FR–3: Offer and Need Management**

- FR–3.1 The system shall allow users to create Offers and Needs containing:
    - Title
    - Description
    - Tags
    - Approximate location (if it is not remote, it is required)
    - Duration (default 7 days)
    - Remote/in-person indicator
  - Capacity (default 1)

- FR–3.2 Users shall be able to renew or extend offers but not shorten their expiration date.
- FR–3.3 Offers and needs shall automatically archive after expiration.
- FR–3.4 Users shall be able to mark their offers as remote.
- FR–3.5 Users shall assign one or more semantic tags when posting.
- FR–3.6 The system shall track the number of accepted participants for each Offer/Need and shall not allow accepting more participants than the declared capacity.
- FR–3.7 Capacity may be increased while a post is active; it shall not be decreased below the current number of accepted participants.

**FR–4: Calendar and Availability**

- FR–4.1 The system shall allow users creating an Offer to define available time slots using an internal calendar.
- FR–4.2 A requester viewing the offer shall be able to select one of the available hours for scheduling.
- FR–4.3 The calendar feature shall not synchronize with any external calendar systems.

**FR–5: Handshake Mechanism**

- FR–5.1 When a user offers help on a posted need, the system shall prompt for an optional short message.
- FR–5.2 The offer shall be marked as pending until the requester explicitly accepts or rejects it.
- FR–5.3 Once accepted, the exchange shall be marked as confirmed and become active.
- FR–5.4 The system shall record the date and duration of the confirmed exchange in both users’ histories.
- FR–5.5 A Need or Offer may accept multiple participants up to its capacity. Each acceptance shall increment the accepted participant count.
- FR–5.6 When accepted participants reach capacity, the post shall be marked Full and no additional requests may be accepted.

**FR–6: Messaging System**

- FR–6.1 The system shall allow text-based communication between participants in an active exchange.
- FR–6.2 Messages shall be private and visible only to participants.
- FR–6.3 Messaging shall be disabled after an exchange is marked complete.

**FR–7: TimeBank System**

- FR–7.1 Each user shall start with an initial balance of 5 hours.
- FR–7.2 The system shall update the TimeBank balance automatically when an exchange is completed:
  - The provider gains hours.
  - The requester loses hours.
- FR–7.3 Users shall not exceed a balance of +10 hours without opening a Need.
- FR–7.5 All TimeBank transactions shall be logged for auditability.
- FR–7.6 For exchanges with multiple participants, the system shall record a separate transaction per participant reflecting the actual hours contributed and received.
 - FR–7.7 Anti-hoarding rule (multi-participant): A provider facilitating a session with multiple requesters shall earn at most the actual session duration once (e.g., a 1-hour session with 3 requesters credits the provider 1 hour total, not 3). Each requester is debited individually (3 requesters each pay 1 hour → total debited 3 hours).

**FR–8: Tagging and Search**

- FR–8.1 The system shall use semantic tags to describe Offers and Needs.
- FR–8.2 Users shall be able to search and filter content by tags.
- FR–8.3 Users shall be able to create new tags freely.
- FR–8.4 Tags shall follow a simple hierarchy inspired by WikiData’s tagging model.
 - FR–8.5 Default ordering for lists and map results shall be by distance from the user’s set location.

**FR–9: Map-Based Visualization**

- FR–9.1 The system shall display Offers and Needs on an interactive map.
- FR–9.2 Locations shall always be approximate, never exact addresses.
- FR–9.3 The map shall visually differentiate between Offers and Needs.
- FR–9.4 The map shall allow filtering by distance, tag, and service type.

**FR–10: Comment and Feedback System**

- FR–10.1 After completing an exchange, both participants may leave a comment on each other’s profile.
- FR–10.2 All comments shall pass through automated text moderation filters.
- FR–10.3 Comments shall be publicly visible on profiles.

**FR–11: Reporting and Moderation**

- FR–11.1 Users shall be able to report inappropriate content or behavior.
- FR–11.2 Moderators shall review and take action on reports (e.g., remove content or warn users).
- FR–11.3 Admins shall have the ability to manage moderators and system-wide settings.
- FR–11.4 Reports and their resolutions shall be logged in the system for transparency.

**FR–12: Archiving and Transparency**

- FR–12.1 The system shall automatically archive expired or completed Offers and Needs.
- FR–12.2 Completed archived content shall be visible under each user’s public profile. Expired items shall be hidden by default on public profiles; owners may access expired items in a private archived view.
- FR–12.3 Users shall be able to view their past exchanges, including dates and durations.

**FR–14: Active Items Management**

- FR–14.1 The system shall provide a dedicated “Active Items” page for authenticated users to manage ongoing participation.
- FR–14.2 The Active Items page shall present separate sections/tabs:
  - My Active Offers
  - My Active Needs
  - Applications I Submitted (pending/accepted)
  - Accepted Participation (exchanges where I’m an accepted participant)
- FR–14.3 Each item on this page shall show status (Pending, Confirmed/Active, Full), capacity/accepted counts, and quick actions (view, message, cancel/withdraw where applicable).
- FR–14.4 The Active Items page shall not display expired or completed items; those are available in Archived views.

**FR–15: Community Forum**

- FR–15.1 The system shall provide a Community Forum accessible to authenticated users with two tabs: Discussions and Events.
- FR–15.2 Discussions tab shall allow users to create discussion topics with title and body, post comments, and search by keywords and tags.
- FR–15.3 Events tab shall allow users to create event posts with title, description, date/time, optional location (approximate or remote), and tags.
- FR–15.4 Forum posts and comments shall be moderated by the same reporting and moderation tools defined in FR–11.
- FR–15.5 Event posts may optionally link to an Offer or Need; such links shall be displayed on both the event and the linked item pages.
- FR–15.6 Forum lists default ordering shall be by recency; users may filter by tag.

**FR–13: Badges**

- FR–13.1 The system shall award badges automatically based on objective criteria derived from system data; no manual endorsements or ratings are required.
- FR–13.2 The system shall display earned badges on the user’s profile and next to the user’s display name on Offer/Need cards.
- FR–13.3 Badge eligibility shall be recalculated on a scheduled basis (e.g., daily). Some badges may be dynamic and expire if criteria are no longer met; milestone badges remain once earned.
- FR–13.4 The initial badge set shall include (at minimum):
  - Helper I/II/III: total hours contributed ≥ 5 / 25 / 100.
  - Exchange Starter I/II: completed exchanges ≥ 5 / 20.
  - Tag Specialist: ≥ 3 completed exchanges under the same primary tag.
  - All‑Rounder: completed exchanges in ≥ 5 distinct tags.
  - Consistent Contributor: ≥ 5 completed exchanges within the last 60 days (dynamic).
  - Veteran Bee: account age ≥ 1 year and completed exchanges ≥ 20.
- FR–13.5 The system shall provide an admin-visible catalog of badge definitions with codes, names, descriptions, and criteria references.
- FR–13.6 Badges shall be informational and non-rating; they shall not affect search ranking or access rights.


### 3.2 Non-Functional Requirements

#### 3.2.1 Performance
- NFR–1 The system shall support at least 500 concurrent users with no more than 3-second response time for page loads.
- NFR–2 Map data and service listings shall load asynchronously for responsiveness.
- NFR–3 Backend API shall handle at least 50 requests per second under normal conditions..

#### 3.2.2 Security
- NFR–4 All user authentication shall use encrypted HTTPS connections.
- NFR–5 Passwords shall be stored as salted hashes.
- NFR–6 User messages and profiles shall be accessible only to authenticated users.
- NFR–7 Location data shall be generalized to prevent revealing exact addresses.
- NFR–8 Admin and moderator actions shall be logged for audit tracking.

#### 3.2.3 Reliability
- NFR–9 The system shall be available 95% of the time in normal operation.
- NFR–10 Data integrity shall be maintained through daily database backups.
- NFR–11 The application shall handle failures gracefully, displaying appropriate fallback messages.

#### 3.2.4 Availability
- NFR–12 In case of temporary downtime, users shall be notified through a maintenance page.
- NFR–13 Archived data shall remain accessible even during limited system maintenance.

### 3.3 External Interfaces

#### 3.3.1 User interfaces
The platform shall include:

- A home map view showing all Offers and Needs.
- A sidebar list view displaying nearby posts as cards.
- Offer/Need forms for creating posts with title, description, tags, and location.
- Profile pages with public activity summaries and comments.
- Badge display on profiles and next to display names where appropriate.
- An "Active Items" dashboard page with sections for My Active Offers, My Active Needs, Applications I Submitted, and Accepted Participation.
- A Community Forum with two tabs: Discussions and Events.
- Admin dashboard for system overview, reports, and tag management.
- Moderator dashboard for reviewing reports and managing content.
- All interfaces shall follow a clean, accessible layout with consistent navigation.
- No accessibility-specific features (screen reader, dark mode) are required in the initial version.

#### 3.3.2 Hardware interfaces

- No dedicated hardware interfaces are required.
- The system will operate on any standard web-enabled device (PC, tablet, or smartphone).

#### 3.3.3 Software interfaces

- Frontend → Backend: RESTful API (JSON over HTTPS).
- Backend → Database: SQL-based interaction (MySQL or PostgreSQL).
- Optional External API: Mapping API for geolocation visualization.
- Containerization: Docker for packaging and deployment.

### 3.4 Compliance

- The software shall comply with open-source licensing terms defined for the project repository.
- All logs related to moderation and transactions shall maintain basic audit trails.
- Data formats (JSON for APIs, SQL for storage) shall adhere to industry conventions.
- The project shall follow basic community data protection principles (no unnecessary personal data).

### 3.5 Design and Implementation

### 3.5.1 Database Requirements

The relational schema shall include:

- Users: id, name, email, password hash, balance, role.
- Offers/Needs: id, type, title, description, location (approx.), creator_id, tags, start_date, end_date, status, capacity, accepted_count.
- TimeBankTransactions: id, sender_id, receiver_id, amount, timestamp, type (exchange).
- Comments: id, from_user, to_user, content, timestamp.
- Reports: id, reported_item_id, reason, reporter_id, moderator_action.
- Tags: id, name, related_tags.
- Participants: id, post_id, user_id, role (provider/requester), status (pending/accepted/declined/completed), hours_contributed.
- UserBadges: id, user_id, badge_code, awarded_at.
- ForumTopics: id, author_id, title, body, tags, created_at, updated_at, status (active/locked/removed), type (discussion/event), event_start_at, event_end_at, event_location.
- ForumComments: id, topic_id, author_id, body, created_at, updated_at, status (active/removed).

### 3.5.2 Design Constraints

- Backend must use either Python (Django REST Framework) or Java (Spring Boot).
- Database must be MySQL or PostgreSQL.
- Deployment must be Dockerized.
- Frontend must be web-based using HTML5, CSS, and JavaScript.
- APIs must follow REST design principles with JSON responses.

## 4. Appendixes

### 4.1 Glossary

| **Term**                    | **Definition**                                                                                                                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Admin**                   | A privileged user responsible for managing moderators, reviewing reports, handling user disputes, and maintaining tag integrity. Has full control over system settings.                           |
| **Archive**                 | A historical record of completed or expired Offers and Needs. Completed items are visible on public profiles; expired items are hidden by default and visible to owners in a private view.       |
| **Calendar (Availability)** | A scheduling component that allows users posting an Offer to specify available time slots for others to book.                                                                                     |
| **Comment**                 | Feedback or short message left by a participant after completing an exchange. Comments are public and automatically filtered for inappropriate content.                                           |
| **Community Guidelines**    | A set of behavioral rules designed to promote respect, trust, and constructive interaction within *The Hive*. These guidelines replace any formal rating or reputation system.                    |
| **Docker**                  | A containerization platform used for consistent deployment and environment replication.                                                                                                           |
| **Handshake**               | The mutual agreement process between a requester and an offerer to finalize a service exchange. The requester must explicitly accept the offer for it to be confirmed.                            |
| **Moderator**               | A user role responsible for maintaining community quality by managing reports, filtering content, and enforcing guidelines.                                                                       |
| **Need**                    | A service request posted by a user (e.g., “Help assembling furniture” or “Assistance with a computer setup”).                                                                                     |
| **Offer**                   | A service proposal posted by a user (e.g., “Tutoring in math” or “Cooking a traditional meal”). Offers can include optional availability hours and can be remote or location-based.               |
| **Profile**                 | A public user page displaying summary information, active and archived Offers/Needs, comments, and TimeBank balance.                                                                              |
| **Remote Service**          | An Offer or Need that does not require physical proximity, such as online tutoring or digital collaboration.                                                                                      |
| **Report**                  | A user-submitted flag indicating inappropriate or unsafe behavior or content.                                                                                                                     |
| **Semantic Tag**            | A descriptive keyword or concept associated with an Offer or Need, such as *cooking*, *tutoring*, or *companionship*. Tags can be created by users and are inspired by WikiData’s semantic model. |
| **TimeBank**                | A virtual currency mechanism where one hour of service equals one TimeBank hour. It promotes fairness and reciprocity within the community.                                                       |
| **User Role**               | Defines permissions and responsibilities: *Regular User*, *Moderator*, or *Admin*.                                                                                                                |
| **Web Application**         | The browser-based interface of *The Hive*, accessible via desktop or mobile devices, used for all interactions, including map viewing, messaging, and management.                                 |
| **Badge**                   | A non-rating visual marker automatically awarded when a user meets objective participation criteria (e.g., hours, exchanges).                                                                      |
| **Capacity**                | The maximum number of participants that can be accepted for a single Offer or Need.                                                                                                               |
| **Community Forum**         | A space in the application with two tabs: Discussions for ongoing community topics and Events for announcements with date/time and optional location.                                              |
| **Discussion**              | A forum topic consisting of a title and body where users can comment and converse asynchronously.                                                                                                 |
| **Event**                   | A forum topic announcing a scheduled happening with date/time and optional location, optionally linked to an Offer or Need.                                                                        |


### 4.2 Supporting Information

[Add wireframes, flowcharts, or diagrams as references.]
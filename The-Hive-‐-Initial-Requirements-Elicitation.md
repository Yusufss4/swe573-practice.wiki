# Initial Requirement Elicit

## Users & Roles

- What roles exist (member, moderator, admin, guest/visitor)?
- How are moderators selected and scoped (by city, by community)?
- What profile fields are required/optional (name, photo, bio, skills, languages)?
- Do we need user verification (email, phone, social media)?
- Do we require identity or background checks? If yes, how and when?
- What would be the difference between guest users and registered members?
- **What would be on the user profile page? Feedback, ratings, badges, history of posts?** 

## Service Posting (Offers & Needs)

### Posts

- What fields are required for a post (title, tags, location radius, availability, time estimate)?
- How long do posts stay active; what’s the expiration/renew policy?
- **Do we allow photos/attachments for posts? Size/type limits?**

### Map & Geolocation

- Will the user set a location for each post? 
- Do we store exact addresses or approximate areas (privacy)?
- **How is location set (pin, address lookup, neighborhood name)?**

### Semantic Tags

- Who defines the initial tag taxonomy?
- **Can users propose new tags; how are they approved/merged?**
- Do tags support synonyms/aliases (e.g., “childcare” ~ “babysitting”)?

### Matching & Discovery

- **How should matching work: by tags, distance, availability, language, accessibility needs?**
- How are posts categorized (offer vs need, one or both)? How we are going to show them in the UI?
- **Do users see a ranked list, a map, or both?**
- Can users “follow” tags or neighborhoods or users?

## TimeBank Currency

- Is it strictly 1 hour = 1 credit across all services?
- **Minimum billable unit (15/30/60 min)?**
- When are hours transferred (upon acceptance, completion, or after confirmation by both parties)?
- Are transfers reversible (disputes, cancellations)?
- How much credit will users start with?

## Workflow (End-to-End)

- **What is the detailed flow from “post” → “match” → “message” → “schedule” → “complete” → “transfer hours” → “feedback”?**
- For example, when the users agree, what happens to offers and needs? Does it get marked as “in progress” or removed from listings? What if they want to keep it open for others? Until when?
- Who can cancel at which step and what happens to time credits?
- Do we need an “availability calendar” for members?

### Messaging & Notifications

- In-app messaging only or email/SMS bridges?
- What notifications are needed (new match, message, reminder, completion request)?

### Feedback, Trust & Safety

- Is there a lightweight feedback note (text + optional “would collaborate again” toggle) instead of ratings?
- How are reports/abuse handled (who sees, outcomes)?
- Safety features (block user, share safety tips, verify phone/email)?

## Moderation & Admin Panel

- What dashboards do moderators need (flagged posts, reports, dispute queue, tag proposals, new user signups)?
- What actions can mods take (hide, edit, freeze account, restore)?
- Audit logs: what’s recorded and for how long?

## Community Forums (“Commons”)

- What spaces exist (topics, groups, neighborhoods)?
- Content types (posts, events, polls, pinned resources)?
- Moderation rules aligned with service posts or separate?

## Onboarding & Education

- First-time user tour?
- Quick post templates (e.g., “Homework help,” “Grocery pickup”)?
- Safety and etiquette tips at key moments (posting, messaging, meeting)?

# Initial Functional Requirements

## Functional Requirements

* Users can register, log in, and log out.
* Users can edit their basic profile including name, location, and short bio.
* Users can post new “Offers” and “Needs” with title, description, tags, and location.
* Users can edit or delete their own posts.
* Posts are displayed on an interactive map and in a list view.
* Users can filter and search posts by tags, distance, or keywords.
* Users can view details of a post and contact the other user.
* Users can send and receive messages inside the platform.
* Users can express interest in an offer or a need.
* Users can schedule a service time with each other.
* Both users can mark a service as completed.
* Users can view their balance and service history.
* Users can leave short feedback after a service.
* Users can report inappropriate content or behavior.
* Moderators can review and remove reported posts or users.
* Admins can manage users, tags, and global settings.
* Posts and users can be blocked or hidden by moderators.
* Tags are used to describe services such as “cooking,” “tutoring,” or “companionship.”
* Users can participate in community forums to share ideas or organize events.
* Users can choose privacy settings for visibility of their posts and profiles.
* Location is shown approximately, not as an exact address.
* Users can open disputes for incorrect or unfair time transfers.

## Non-Functional Requirements
* The system should be available 99.5% of the time.
* The map and search results should load within a few seconds.
* All communication must be encrypted (HTTPS).
* Passwords must be securely stored and protected.
* Personal data must be encrypted and not shared publicly.
* The platform should protect against spam, abuse, and security attacks.
* User data should be backed up daily and restorable.
* The platform should be easy to navigate and mobile-friendly.
* The design should work on all major browsers and mobile devices.
* The system should store logs and errors for maintenance and debugging.
* The codebase should be easy to maintain and update.

## Notes after the Week 2 Lesson

**Questions that we also need to answer.**
- How are we going to make sure that our platform is not toxic?
- How are we going to measure success of the platform?

**Some answers for elicitation.**
- Minimum is one hour.
- Location is optional. The user will decide or can share only an area.
- A handshake is required for services and offers.
- There will be an expiration rate for offers and services.
- Profiles are required to keep track records and comments.
- No voting system, but community guidelines will be used.
- Online services can be offered.
- A calendar feature will be implemented.
- No identity check will be required.
- A 10-hour limit will apply for reciprocity.
- Tags will be predefined, but users can add their own.
- Semantic tagging can be supported.
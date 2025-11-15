This lesson learned documentation is written after the customer presentation demo in 11.11.2025.

## What Is Accomplished

- FastAPI backend with JWT authentication, PostgreSQL database via SQLModel ORM, modular API routers for different domains (auth, offers, needs, handshakes), and a React TypeScript frontend with Material-U.
- Solid authentication with user registration, user login and logout with user profiles that includes stats like hours given, hours received, completed exchanges and badges.
- APIs for creating, deleting and applying to Needs and Offers along with Tags.
- Multiple participant management for accepting or denying a partipicant for user’s own need or offer. (Handshake mechanism)
- TimeBank system for balance tracking, audit history, with 10-hour reciprocity limit.
- Text and tag search along with various filters and toggles like by type and remote filtering.
- A working map that lets users discover by location and put a location on a map.
- Solid SRS with a few missing points such as chat usage.

## Requirement Reflection

- Overall the SRS covers most of the requested features from the application except some missing point such as,
    - Details of timeslot usage, how multiple times and hours and can be selected.
    - In SRS location usage “FR–9.2 Locations shall always be approximate, never exact addresses.” is written as like this but it is unclear how we are going to show this on a map or how will user be able to write only a Location such as Taksim, or will user be able to do that?
- Most of the features we saw in the demo was in the prepared SRS such as chat usage, end-to-end handshake process, community forum, badges etc.

## Configuration Management Reflection

- LLMs did most of the configurations such as database, frontend, and backend connections by using .env files. So probably right now all the values are default and the application could be easy to hack.
- In the deployment, the reason I had problems was because of the configurations. I could not fix them in time because I actually didn’t know how the application was engaging with the configuration files.
- For next time, my goal will be to learn which parts of the application are connected with what, and through which configuration.
- Docker is really useful for running our application with one line.


## Use of AI Reflection

- ChatGPT and Gemini is used for refining the SRS and user scenerios. Figma AI is used for Mockup frontend designs. For backend and frontend mostly Claude 4.5 is used.
- I realized that they are really slow, especially while Claude 4.5 is developing a feature sometimes I had to wait 10-15 minutes. Really disturbing the developer experience. To eliminate this, I think application should be divided such a way that multiple agents could work together.
- Because that I’m an embedded software developer and I spent most of my time writing C application for low-level devices, my experience about frontend or backend, or application development is non-existent. So for me without AI this project would be near impossible.
- AI is an excellent tool for MVPs or customer-facing tools because your goal is to show how an application might look or to gauge the customer's willingness. You're also learning things you hadn't considered until you have a working application, so it's valuable for that as well.
- For a real application that will be used by actual people, if you can't or don't review what the AI is producing, you'll end up with extremely spaghetti code, and it will spiral into trash code.
- An SRS was extremely helpful for the AI. Without it, I would have had to enter many more prompts and provide much more context. So in my next projects, I won’t just dive into programming. I’ll start by writing an SRS.

## Demo Presentation Reflection

- **Story**

My grandmother gave our family an old vintage upright piano because she can't play it anymore. She wants us to play it, and I also want to learn. Unfortunately, it's out of tune and the keys are hard to press. I needed to get it tuned, and I also want to learn how to maintain it, maybe even learn from someone directly. So I used The Hive to find a piano mechanic.

"Mert" is a young musician who just started working at a local shop. He knows a bit about pianos and wants to gain more experience. He has tuned and repaired a few pianos at the shop. He's looking for a change, so he uses Hive and reaches out to me. He seems like a cool guy, so why not let him do his job?

In the end, I’ll get to know someone from a music shop near me, I might learn how to tune a piano myself, and most importantly, my grandmother will be extremely happy when she visits and hears the piano sounding like it did in her younger days.

- **Feedback on Story**
    - The story was actually good. I received positive feedbacks from students. I think it was touching, and in today’s world where thousands of applications are published every day, the story matters a lot. It’s what sells.
    - In the story, I mentioned money, but that was a crucial mistake. Our goal is not money, our goal is connecting with people. For tuning, the reason I don’t want to work with a professional is that they may not be as willing to share their knowledge with me. Their goal is to come, do the job, and leave. But with a student or an intern, I could also learn from them in case I need to fix it myself next time.
- **Demo Preparation**

I didn’t prepare exactly what I was going to do in the demo. I should have planned what to enter, what time to select, what location to choose, etc.

- Other Points

Learned the missing or confusing points in my application from other student’s applications such as how they used chat, such as creating a chat group for handshake process or how they used the time and calendar for available times.

I could not deploy the application in time because of the configuration problems. I should have spent more time on that.

## What Went Well

- In an extremely limited time (approximately 2 days), I managed to write and present an end-to-end offer-need process. I wasn’t sure I could do it, but with the help of AI, I managed it to do it. So kudos for that.
- The story was good, except for some parts (as explained in the demo presentation reflection)

## What Want Bad

- Lack of deployment.
- Demo scenario (explained in Demo Presentation Reflection)
- I couldn’t select the time on the demo presentation because the UI was a bit confusing, even I got lost on that screen. for selecting PM/AMs I’m going to change it.

## What Would I do Differently

- Every problem, in the end, comes down to time. I underestimated the project and spent the weekend on other things. With more time, I could have done things better.
- Try deployment first, I was expecting it to work in a couple of minutes, not hours.
- Check the API documenation in regards to how to things are going to work. While writing the application I had to update the API outputs couple of times because I realized the missing points while I was developing the frontend.
- Feed the OpenAPI JSON file to Claude 4.5 while developing the Frontend instead of letting it to figure the APIs from backend. I think it was slowing the LLM a lot.

## Where Am I Right Now?

- Well written SRS with some missing points that I know how to fill.
- Good backend with many features implemented. Code and APIs could be refactored for much easier usage. Right now there is a lot of duplication.
- A working frontend but some missing features like chat, forum, comments.

## What Activities Do I Need to Next?

- Update the SRS for missing or confusing points such as chat usage, timeslot usage, location selecting usage.
- Update the backend for comments, chat, forum, automatic badge transfer. Also refactor and simplify some of the APIs. There are a few duplications.
- change time selection, add chat, rewrite some parts of the UI.
- Change time selection with simpler usage, add chat, change some bright colors, refactor code.
- Fix deployment.
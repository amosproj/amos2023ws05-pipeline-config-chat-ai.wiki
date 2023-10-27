# Greetings Team!
On _Friday at 14:30 UK / 15:30 CET_, we've scheduled a meeting with our IP to address two primary concerns:
1. Delineate the project requirements (both product and technical).
2. Address questions related to the configuration of the SD's environment.
## Clarifying the Project Requirements
During our recent Wednesday session, several team members voiced concerns about ambiguities surrounding the project requirements. To streamline our discussions and ensure we're all on the same page, let's categorize our requirements into **product** and **technical** segments. We suggest to use this differentiation for the whole length of the project.

**Product Requirements** aim to paint a holistic picture of the project. This encompasses the broader vision, user experience, integration touchpoints, and expected business outcomes. Think of it as our compass – guiding us towards what the end user and stakeholders really want.

**Technical Requirements**, on the other hand, are our roadmap. They offer a granular breakdown of technical specifics, integration details, implementation guidelines, performance expectations, and protocols for error handling.

Below, you'll find sample questions related to both these domains. We the POs will ask the product-related questions. Your task as SDs will be to inquire about the technical questions during the IP meeting and in subsequent direct interactions with the IP.

Reminder: Our immediate task post-meeting is to draft a software architecture blueprint, so please ask enough questions to get a clear picture of this. Dive into the feature board to get an in-depth view of the architecture document's expected content.

## Setting Up the SD's Environment
The task of "environment setup" is flagged as "in progress" and is earmarked for all our SDs. Obi, in a recent chat, highlighted a glitch with his setup, something the IP might have insights on. Unfortunately, Obi might not make it to the meeting. If any of you have encountered a similar issue, it would be great if you could represent the concern in his stead.

Your thoughts, suggestions, and feedback are crucial. Let's use our Telegram group to discuss, brainstorm, and fine-tune the agenda based on this note. 

Aloha and Shalom,
Your POs


***
## Question samples
**Note: These are just examples, you, the SDs, don't have to use them. This part is intended to reflect the difference between the product requirements to technical requirements.**
### Product questions (to be asked by the POs)
1. Purpose and Goals:
* What are the primary objectives of integrating a chat AI for the RTDIP configuration? (What will the product be used for)
* Who are the primary users or stakeholders, and what are their specific needs? *Meeting
2. User Experience:
* Do you have a specific vision or design in mind for the user interface?
* How do you envision users interacting with the chat AI? Are there specific commands or natural language prompts they should use?
* What is the expected user journey from starting a conversation to completing the RTDIP configuration? *Meeting
3. Integration:
* Are there any existing systems or platforms that the chat AI needs to integrate with?
* How will the RTDIP chat AI interface be accessed – standalone application, web interface, integrated into another system?
4. Features and Scope:
* What specific features or functionalities are must-haves versus nice-to-haves? * Meeting
* Are there any security or authentication considerations for accessing and configuring the RTDIP?
5. Success Metrics:
* How will the success of the chat AI be measured?
* Are there specific KPIs (Key Performance Indicators) that we should be aware of?

### Technical questions (to be asked by the SDs)

(IMPORTANT QUESTIONS)
1. Technical Details:
* "This project is to develop a chatAI based user interface for the description and configuration of RTDIP data pipelines."  LIKE MORE CLARIFICATIONS ?
* Provide us with a demo where we can see how the pipeline will be executed? We run on Spark session errors while trying to build the pipeline from the "jobs" section under "Pipelines".
* Do you have specifications for how the PySpark configuration block should be generated or formatted? (because we faced the Databricks component requirements).
* Expectations for the architecture of the project ? 


(OPTIONAL QUESTIONS)
2. Implementation:
* U guys said that u want us to use Flask as a frontend framework ? why not like Django (JUST TO MAKE SURE , not oblig question)
[* What are the performance expectations for the chat AI? (Response time, handling multiple users, etc.)]
3. Testing and Deployment:
* What are the testing requirements or criteria for the chat AI interface?


***
## Agenda
* Intro (new member- Avi)
* SDs, go through what was done already
* Try to get an answer for the three product questions (marked in the questions list by *Meeting) and three technical questions (under "Important questions"). Ask alternatively (one product, one technical and so forth)
* Explain to IP that the rest of the questions will be sent by email
* Set up a recurring meeting date and time with IP

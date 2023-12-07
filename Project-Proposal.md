# Planme
This is the GitHub Wiki Version of the [ISP Project Proposal: PlanMe](https://docs.google.com/document/d/1fFm_LT_nZxrnQ1NdVJuQ402GhvP2O8h8FVFcYGbfUHM/edit?usp=sharing) on Google Docs (**Required a KU account to access the Docs version**).

## Description
PlanMe is a web application to help students who use Google Classroom to plan and keep track of their assignments more easily. The application will provide a “Task Board” that integrates the concept of the “Todo Board” to help students observe their progress more easily and be able to plan the workload more efficiently. Instead of using a paper-based or separate application to track all the tasks manually, PlanMe will automatically provide an assigned task on Google Classroom to the app.

## Background
Google Classroom is a great tool for teachers and students to manage their course assignments. It currently has 150 million users and it’s widely used by many campuses, obviously in KU. However, with limited tools provided for planning, students might need to rely on a separate app (e.g. Notion) to keep track of their work progress. 

These problems made us think about creating an easier way for students to track their assignments in Google Classroom. Planme will implement the concept of a “Task Board” to help the students plan and organize their assignments better.


![Mockup_001](https://github.com/PlanMeProject/PlanMeDocumentation/assets/33195267/7b2bf081-a8b8-43e8-b586-f39891293d10)

> ^ The Mockups image of the “Todo Board” page for PlanMe

## Inspired and Similar Products

### [Google Classroom](https://classroom.google.com/)
Google Classroom is the academic-purpose platform developed by Google which has 150 million users. KU adopted the platform as the main platform to manage student class materials. However, Google Classroom has limited tools to help students plan their assignments, and manage their priorities on their workload.

For more information about Google Classroom, visit:
[Google Classroom Wikipedia Page](https://en.wikipedia.org/wiki/Google_Classroom)

### [Notion](https://www.notion.so/)
The Notion is a notetaking, planner, and dashboard web application. In a similar aspect to our project, Notion provides the user with multiple views to manage the user’s notes and plan. However, with a lack of connection with Google’s Credentials, in this case, Google Classroom, the user will not be able to automatically pull the information from the Classroom to their dashboard in the application.

For more information about Notion, visit:
[Notion (productivity software) Wikipedia Page](https://en.wikipedia.org/wiki/Notion_(productivity_software))

### [Trello](https://trello.com/)
Similar to Notion, Trello is a planning application, mainly focused on team management. The site provides multiple views which teams can use to manage their workflow. Although it’s a great tool for team management, it does not have a Google Connection like Notion. The site also suit more to a team that’s not our target audience which is the individual student who want to plan their Google Classroom task.

For more information about Trello, visit:
[Trello Wikipedia Page](https://en.wikipedia.org/wiki/Trello)

## Main Features
1. **Dashboard**: PlanMe will provide multiple dashboard views including:
    1. Task Board: The view that provides tasks in a to-do board that users can drag & drop their tasks to update the task progress. This view can show the overview of the progress of all the tasks.
    2. Weekly: The view that provides tasks from a weekly perspective. This view helps the user keep track of short-span tasks that are about to be due.
    3. Monthly: The view that provides tasks from a calendar-like perspective. This view helps the user keep track of long-span tasks.
2. **Automate Summarization**: PlanMe will provide a Natural Language Model to summarize the assignment description into a shorter concise gist.
3. **Data Visualization**: Users can create smaller sub-tasks inside a task to track the progress in the sub-level. The progress can be visualized in the view to shorten the workload estimation time to just a glimpse.
4. **Task-to-Steps**: Using a Natural Language Model, PlanMe will create a list of bullet points that summarize a set of steps or tools the user might need for the task.
> Note: The Natural Language Model handling the Automate Summarization and Task-to-Steps are two separate models.

## Team Members
|Name|GitHub Profile  |
|--|--|
|Nanthawat Duang-ead  | [D7NAMITE](https://github.com/D7NAMITE)|
|Phumrapee Chaowanapricha|[PhumrapeeC](https://github.com/PhumrapeeC)|
|Krittin Setdhavanich|[Jwizzed](https://github.com/Jwizzed)|
|Yanatchara Jeraja|[Yanatg](https://github.com/Yanatg)|

## Development Plan
Our Development Plan, Process, Components, and Tools are stored in [[Development Plan Wiki Page|Development Plan]]

## Major Risks
These are the potential risks we might face during the development:
1. Google OAuth and connection to the Google Classroom’s API are required.
1. MUI (The front-end related library) is planned to be implemented into the project to improve the UI/UX design.
1. The implementation of Firebase to the authentication part of the application.
1. The implementation of the Natural Language Model that’s responsible for the AI Summarization feature of the application.
1. The application requires separate deployment (Front-End and Back-End separate deployment).
1. Lack of practical experience in working with software processes. Which can cause an inaccurate estimation of the workload.




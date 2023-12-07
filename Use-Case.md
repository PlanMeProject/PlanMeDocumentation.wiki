## Planme Use Case Diagram
![Planme Use case diagram](https://github.com/PlanMeProject/PlanMeDocumentation/assets/33195267/8fe28fe7-556e-475d-9d54-513c09e76467)

## Brief Use Case
- **Observe taskboard** view: The user clicks into the taskboard view or the User stays in the taskboard view as the default page. The view will show the tasks of users retrieved from Google Classroom in the to-do board format. Users can change the progression of the task by drag n' drop.
- **Observe weekly view**: The user clicks into the weekly view. The view will show the tasks of users retrieved from Google Classroom in the weekly calendar format.
- **Observe the monthly view**: The user clicks into the weekly view. The view will show the tasks of users retrieved from Google Classroom in the calendar format.
- **Observe task information**: The user clicks into the task card on any view. It will show the task information e.g. name, description, sub-task.
- **Observe sub-task**: The user clicks into the task card on any view. The sub-task will be available in the task information if there're already exists.
- **Create sub-task**: The user clicks into the task card on any view. The user will be able to list a checklist of sub-tasks.
- **Modify sub-task**: The user clicks into the task card on any view. The user will be able to change the sub-task information.
- **Delete sub-task**: The user clicks into the task card on any view. The user will be able to delete the sub-tasks.
- **Create a task (Google Classroom)**: The data retrieved from Google Classroom appear as tasks in each view.
- **Trigger the summarization model**: The user triggers the summarization model. The model collects the description of the task and returns the summarization of the text.
- **Trigger the task-to-step model**: The user triggers the task-to-step model. The model collects the description of the task and returns the list pf steps generated according to the description.

## Casual Use Case

### Create task (User)

**Main success scenarios**:
    - The User be able to create the task

**Alternative scenarios**:
    - **The required fields were not filled** The User will stuck on the task creation page. The indicator appears to instruct the user to fill in the needed fields.


## Fully Dressed Use Case

### Login (and data retrieve)

- **Primary Actor**: User
- **Stakeholders**: 
    - User (logging in)
    - Google Classroom (Provide the credentials and data of the User)
- **Precondition**: 
    - The User must not log in yet.
- **Success Guarantee**:
    - The User needs to have a Google Account.
- **Main Success Scenario**:
    1. The client visits the authentication page
    2. The client clicks the Google login on the authentication page
    3. Shift to the Google Sign-in (Google Credential)
    4. Client Key in Google account
    5. After the login, the system pulls the Classroom assignment information from the Google Credential.
    6. The client was redirected back to the main page
- **Extension**:
    - **Login Failure**: If the User fails to log in, the User will be returned to the login page. The User will get the error indicating the login failure.
    - **User doesn't have a Google Account**: The Google credential will suggest the User log in or sign in to the Google account.
- **Special requirements**
    - Functionality: 
        - The Google Classroom must be able to respond to the request.
    - Usability
        - The login page must be simple enough that the User understands what to do.
    - Reliability
        - The login must available at all time (when there is no problem on Google API)
    - Performance
        - The login and data collection must finish within 30 seconds.
    - Supportability
        - The login component must be easy to maintain and modular from other components.
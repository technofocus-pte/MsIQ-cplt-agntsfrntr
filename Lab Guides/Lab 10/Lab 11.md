# Lab 9: Build and Deploy a Project Management Assistant with the Microsoft Teams SDK

**Duration:** 30 minutes

## Lab scenario

**Zava Retail** is a retail company with stores and digital commerce operations, supported by technology teams that manage multiple business and customer-facing projects. **Maya Kapoor, a Project Manager at Zava Retail,** manages several projects and needs to stay informed about project progress, risks, priorities, upcoming meetings, and stakeholder updates.

To help project teams work more efficiently, **Christine Parker, CTO** at Zava Retail, has asked the technology team to introduce a project-management assistant directly in Microsoft Teams**,** where teams already collaborate, hold meetings, and share project updates. Using the **Microsoft Teams SDK**, you will build a **Zava Project Status Assistant** that can support multiple projects and help users quickly access project information and take action from within Teams. For this lab, **Project Phoenix** is used as an example project with an **At Risk** status, a customer review scheduled for **tomorrow**, **three open issues**, and **two remaining deployment tasks**. You will build the assistant using Python, run it locally, expose it through a **Microsoft Dev Tunnel**, register it using the **Teams Developer CLI**, and interact with it directly in Microsoft Teams.

## Key persona

### Maya Kapoor — Project Manager, Zava Retail

Manages multiple projects and uses the **Zava Project Status Assistant** to quickly check project status, priorities, meeting preparation, and project updates.

### Objectives

By the end of this lab, you will be able to:
- Create a Python-based application using the Microsoft Teams SDK.
- Configure a Python virtual environment and install the required dependencies.
- Build a project-focused assistant that responds to Project Phoenix queries.
- Implement message-handling logic and response functions for project status, daily priorities, and meeting preparation.
- Understand the application structure, key components, and message-handling workflow of a Teams SDK application.
- Run and test the assistant locally using the Microsoft 365 Agents Playground.


## Exercise 1 - Create the Teams SDK project

In this exercise, you create the foundation for the **Zava Project Status Assistant** using the **Microsoft Teams SDK for Python**. You also create a Python virtual environment and install the dependencies required to run the application.

### What is the Teams SDK?

Teams SDK is a suite of packages for building agents and applications on Microsoft Teams. It handles authentication, event routing, and Teams-specific plumbing so you can focus on your app's logic. Using this, you can create  AI-powered agents, message extensions, embedded web apps, Adaptive Cards, dialogs, Microsoft Graph integrations, and more across TypeScript, C#, and Python.

### Task 1 - Create a project

1. Open Command Prompt as administrator and login into teams using the following command:

    `teams login`

    If the above command gives an error then you can use the following command:

    `teams login --device-code`

    ![A screen shot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image1.png)

2. Open the link in your web browser, then enter the code. Select the current username to log in.

    ![A screenshot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image2.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image3.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image4.png)

3. Click **Continue,** and after that close the window.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image5.png)
  
    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image6.png)

4. Run the following command to log in to Azure.

    `az login`

5. Select the current user.
   
   ![](./media/img34.png)

6. Enter +++1+++
   
   ![](./media/img35.png)
   
7. Check the status of the Teams login. Make sure it shows Sideloading: enabled.

    `teams status`

    ![A screenshot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image7.png)

8. After successfully logging in, create a new project using the following command:

    `teams project new python project-assistant --template echo`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/a1.png)

9. Enter +++Y+++ and hit Enter. This confirms you want to scaffold a new Python-based Teams app named project-assistant using the echo template.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/a2.png)

10. Move into the project:

    `cd project-assistant`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/a3.png)


### Task 2 – Install dependencies

1. Create and activate a virtual environment:

    `python -m venv .venv`

    `.venv\Scripts\activate`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image11.png)

2. Install all the dependencies using the following command:

    `pip install -e .`

    ![A screenshot of a computer program AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image12.png)


## Exercise 2 — Build the Project Assistant

In this exercise, you will transform the starter Teams SDK echo application into a business-focused project assistant for Project Phoenix. You will add project data and message-handling logic to provide status updates, priorities, and meeting preparation.

### Task 1: Create the Project Assistant agent in Teams SDK

1. Open Visual Studio Code and select open folder->in the pop-up window search **project-assistant** folder and select that folder to open.
  
    ![A screenshot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image13.png)

2. Navigate to .\src\main.py and replace the current content with the following code:
    ```
    from microsoft_teams.apps import App, ActivityContext
    from microsoft_teams.api import MessageActivity
    
    # ---------------------------------------------------------
    # Create Teams application
    # ---------------------------------------------------------
    app = App(skip_auth=True)
    
    
    # ---------------------------------------------------------
    # Project Phoenix sample data
    # ---------------------------------------------------------
    PROJECT = {
        "name": "Project Phoenix",
        "owner": "Priya Nair",
        "status": "At Risk",
        "customer_review": "Tomorrow",
        "open_issues": 3,
        "deployment_tasks": 2,
        "next_milestone": "Production deployment",
    }
    
    # ---------------------------------------------------------
    # Project status
    # ---------------------------------------------------------
    def project_status():
        return f"""
    **Project Phoenix — Current Status**
    
    **Overall status:** {PROJECT["status"]}
    
    **Project owner:** {PROJECT["owner"]}
    
    **Customer review:** {PROJECT["customer_review"]}
    
    **Open issues:** {PROJECT["open_issues"]}
    
    **Deployment tasks remaining:** {PROJECT["deployment_tasks"]}
    
    **Next milestone:** {PROJECT["next_milestone"]}
    
    **Recommended priority:**
    Complete the remaining deployment tasks before the customer review.
    """
    
    # ---------------------------------------------------------
    # Meeting preparation
    # ---------------------------------------------------------
    def meeting_preparation():
        return """
    **Phoenix Project Meeting Preparation**
    
    **Meeting purpose**
    
    Review customer-release readiness for Project Phoenix.
    
    **Key discussion topics**
    
    • Deployment readiness
    • Open issues
    • Customer review preparation
    • Production deployment
    
    **Open decisions**
    
    • Confirm owners for the remaining deployment tasks.
    • Confirm that critical issues are resolved.
    • Confirm readiness of the customer review package.
    
    **Questions to raise**
    
    1. Are all remaining deployment tasks assigned?
    2. Are the three open issues being actively tracked?
    3. Is the customer review package ready?
    4. Are there any risks that could affect production deployment?
    """
    
    # ---------------------------------------------------------
    # Today's priorities
    # ---------------------------------------------------------
    def priorities():
        return """
    **Today's Phoenix Priorities**
    
    1. Complete the remaining deployment tasks.
    2. Review the three open issues.
    3. Confirm customer-review readiness.
    4. Verify the production deployment checklist.
    
    **Why this matters**
    
    The customer review is tomorrow, so deployment readiness is currently
    the highest priority.
    """
    
    # ---------------------------------------------------------
    # Normal Teams message handler
    # ---------------------------------------------------------
    @app.on_message
    async def handle_message(ctx: ActivityContext[MessageActivity]):
        text = (ctx.activity.text or "").lower().strip()
    
        print(f"[USER] {ctx.activity.text}")
    
        if (
            "status" in text
            or "project status" in text
            or "how is phoenix" in text
        ):
            await ctx.send(project_status())
            return
    
        if (
            "meeting" in text
            or "prepare me" in text
            or "meeting preparation" in text
        ):
            await ctx.send(meeting_preparation())
            return
    
        if (
            "priority" in text
            or "priorities" in text
            or "what should i focus" in text
            or "what should i do" in text
        ):
            await ctx.send(priorities())
            return
    
        await ctx.send(
            "I can help with Project Phoenix.\n\n"
            "Try:\n"
            "• What is the current status of Project Phoenix?\n"
            "• Prepare me for my Phoenix project meeting.\n"
            "• What should I focus on today?"
        )
    
    # ---------------------------------------------------------
    # Start application
    # ---------------------------------------------------------
    if __name__ == "__main__":
        import asyncio
    
        asyncio.run(app.start())
    ```

    >[!Note] skip_auth=True** is intended for local unauthenticated Playground testing, not the Teams channel. So when we move the agent to production, we should remove this.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image14.png)
  
3. Select CTRL+S. If you get an error while saving, select Save as administrator.

## Exercise 3 — Understand the Project Assistant Code(Read Only)

Now that you have created the Project Assistant, let's review its structure and key components. Understanding how these components work together will help you extend the assistant with additional capabilities.

1. **Project Structure**

    The Project Assistant uses a simple project structure:

    project-assistant/

    ├── src

    └── main.py \# Main application code

    src/: Contains the application source code.

    main.py: The entry point of the application. It defines the project information, response functions, message handling, and application startup.

2. **The App Class**

    The heart of an application is the App class. This class handles all incoming activities and manages the application's lifecycle. It also acts as a way to host your application service.

    ```
    from microsoft_teams.apps import App, ActivityContext
    from microsoft_teams.api import MessageActivity

    app = App()

    ```

    The app configuration includes a variety of options that allow you to customize its behavior, including controlling the underlying server, authentication, and other settings.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image15.png)

3. **Project Information**

    The assistant needs information about Project Phoenix to provide useful responses. This information is stored in a Python dictionary.
    ```
    PROJECT = {
        "name": "Project Phoenix",
        "owner": "Priya Nair",
        "status": "At Risk",
        "customer_review": "Tomorrow",
        "open_issues": 3,
        "deployment_tasks": 2,
        "next_milestone": "Production deployment",
    }

    ```

    Each key represents a piece of project information that can be used by the assistant when generating responses. This approach also makes it easy to update the project details without changing the message-handling logic.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image16.png)

4. **Response Functions**

    The assistant uses separate Python functions to generate responses for different types of requests.

    For example:
    ```
    def project_status():
        return f"""
        **Project Phoenix — Current Status**

        **Overall status:** {PROJECT["status"]}
        **Project owner:** {PROJECT["owner"]}
        **Customer review:** {PROJECT["customer_review"]}
        """

    ```

    The application also includes functions for meeting preparation and daily priorities:
    - project_status() — Provides the current project status.
    - meeting_preparation() — Provides information to help prepare for a
    project meeting.

    - priorities() — Provides the recommended project priorities.

    Separating these functions keeps the response logic organized and makes the application easier to extend.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image16.png)


5. **Message Handling**

    Teams applications can respond to different types of activities. In this application, the assistant responds to incoming messages using the @app.on_message handler.

    ```
    @app.on_message
    async def handle_message(ctx: ActivityContext[MessageActivity]):
        text = (ctx.activity.text or "").lower().strip()
    ```

    The handler receives the incoming message through the ActivityContext and reads the text sent by the user. The application then checks the message to determine what information the user is requesting. For example:

    ```
    if "status" in text:
        await ctx.send(project_status())
        return
    ```

    When a user asks about the project status, the application calls project_status() and sends the result back to the user.

    The same approach is used to handle meeting preparation and priority-related questions.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image17.png)

6. **Sending Responses**

    The ctx.send() method sends a message from the assistant back to the user in Teams.

    `await ctx.send(project_status())`

    In this example, the project_status() function generates the response and ctx.send() delivers it to the Teams conversation.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/a4.png)

7. **Fallback Response**

    Not every user message will match the conditions defined in the application. When no matching keyword is found, the assistant provides examples of questions that it can handle.
    ```
    await ctx.send(
        "I can help with Project Phoenix.\n\n"
        "Try:\n"
        "• What is the current status of Project Phoenix?\n"
        "• Prepare me for my Phoenix project meeting.\n"
        "• What should I focus on today?"
    )

    ```

    This gives the user guidance instead of leaving the message unanswered.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image18.png)

8. **Application Lifecycle**

    The application starts when main.py is executed.

    ```
    if __name__ == "__main__":
        import asyncio
        asyncio.run(app.start())

    ```

    This code initializes your application server and, when configured for Teams, also authenticates it to be ready for sending and receiving messages.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image19.png)


## Exercise 4 — Run the agent locally

In this exercise, you start the Python application and verify its message-handling logic before connecting it to Microsoft Teams. Testing locally first helps you catch code or dependency issues before you introduce the Dev Tunnel and Teams registration steps.

1. Navigate back to the command prompt and start the development server using the following command.

    `python .\src\main.py`

    >[!Note] Keep this window running; do not close this window.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image20.png)

2. In the console, you should see a similar output:

    The HTTP server is now listening on port 3978.

3. Now open a new command prompt as administrator. Test your agent locally without sideloading it into Teams, using the Microsoft 365 Agents Playground. So run the following command in the command prompt to open the M365 Agent Playground:

    `agentsplayground -e http://localhost:3978/api/messages -c emulator`

    ![A screenshot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image21.png)

    **Note**: Select Allow if you get any pop-up.

4. Enter the following prompts:

    Prompt 1: +++Hello+++

    ![A screenshot of a computer AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image22.png)

    ![A screenshot of a chat AI-generated content may be incorrect.](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image23.png)

    Prompt 2: +++What is the current status of Project Phoenix?+++

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image24.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2010/media/image25.png)

5. Close the window to end the M365 playground, and press CTRL + C in both windows to end the current process.


## Summary

In this lab, you created a Zava Project Status Assistant using the Microsoft Teams SDK for Python. You configured the development environment, created the application, and implemented message-handling logic to respond to project-related queries. You added sample Project Phoenix data and built response functions to provide project status updates, highlight daily priorities, and support meeting preparation. You also explored the application's structure, including the App class, message handlers, response functions, and application lifecycle. Finally, you ran the application locally and tested its responses using the Microsoft 365 Agents Playground, gaining practical experience in building and testing a Python-based assistant with the Microsoft Teams SDK.

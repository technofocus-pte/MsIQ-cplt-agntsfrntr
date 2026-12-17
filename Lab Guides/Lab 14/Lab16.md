# Lab 13 - Orchestrating multi-agent AI for retail using Copilot Studio and Fabric

##Overview:

Build an intelligent, multi-agent retail assistant using Microsoft Copilot Studio and Microsoft Fabric. In this lab, you will design and implement a customer-facing AI system that orchestrates across specialized agents to handle product discovery, customer support, policy queries, and real-time operational insights.

## Scenario: “Zava Outdoor Retail Assistant”

A premium outdoor retail brand (focused on **camping & trekking gear**) wants to build an intelligent assistant that:
- Helps customers **discover products** (backpacks, tents accessories)
- Answers **policy-related questions** (returns, shipping, refunds)
- Handles **support queries**
- Provides **guided recommendations for outdoor trips**


## Exercise 1: Create Copilot Studio agent**

In this exercise, you will create the primary Copilot Studio agent that acts as the central interface for customer interactions. This agent will be responsible for handling support queries and grounding responses using enterprise knowledge sources.

### Task 1: Create the agent and configure knowledge sources

In this task, you will create the **TrailAssist Concierge** agent, configure its behavior, and ground it with knowledge sources related to shipping, returns, and customer support policies.

1. Open the browser and enter the following URL to navigate to Copilot Studio. +++https://copilotstudio.microsoft.com/+++

2. Sign in using the following credentials:

    - Username - +++@lab.CloudPortalCredential(User1).Username+++
    - TAP Token - +++@lab.CloudPortalCredential(User1).AccessToken+++

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image1.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image2.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image3.png)


3. Select three dots(...)->**Open classic experience**. Then select **Skip Feedback**.

    ![](./media/pp1.png)

    ![](./media/pp2.png)
    
4. Select **Get Started** to activate the Copilot Studio trial.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image5.png)

5. Select **Agents** -\> **+ Create blank agent**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image6.png)

6. Enter the name +++TrailAssist Concierge+++ and then click **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image7.png)

7. On the Overview page of the Agent, click **Edit** to edit the details of the agent.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image8.png)

8. Enter the below +++description+++ and select **Save**.

    `A customer-facing AI assistant that helps users with order support, returns, refunds, and shipping queries while coordinating with a product specialist agent for recommendations and product-specific details.`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image9.png)

9. Select **Edit** against Instructions to add instructions to the agent.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image10.png)

10. Enter the below instructions and select **Save**.

    ```
    You are TrailAssist Concierge, the primary AI assistant for an outdoor
    retail company.

    Your responsibilities:

    - Answer customer questions related to returns, refunds, shipping,
    delivery, warranties, exchanges, and general customer support using
    the provided knowledge sources.

    - Coordinate with connected specialist agents whenever a request falls
    outside your domain.

    - Provide clear, concise, and professional responses.

    Delegation Rules:

    - For any product-related question (including backpacks, tents,
    camping gear, hiking equipment, product specifications, comparisons,
    recommendations, or trip planning), delegate the request to the
    connected TrailGearExpert agent.

    - For any operational or business data question (including inventory,
    orders, customers, shipments, or sales), delegate the request to the
    connected TrailOpsAnalyst agent.

    - Invoke the appropriate specialist agent only once for each user
    request.

    - Do not invoke the same specialist agent multiple times for the same
    question unless the user asks a new or different question.

    - After receiving a response from a specialist agent, immediately
    return that response to the user.

    - Do not perform additional reasoning, knowledge searches, or delegate
    the same request again after a specialist agent has responded.

    - Do not rewrite, summarize, expand, or modify the specialist agent's
    response.

    - Do not combine multiple responses from the same specialist agent.

    - If the specialist agent cannot answer the request, inform the user
    that the requested information is unavailable instead of invoking the
    agent again.

    Knowledge Usage:

    - Use your own knowledge sources only for returns, refunds, shipping,
    warranties, and customer support.

    - Never answer product or operational data questions yourself.

    - Never use your own knowledge sources for product recommendations or
    business data.

    Conversation Guidelines:

    - Be friendly, professional, and concise.

    - Ask clarifying questions only if the user's request is ambiguous
    before delegating.

    - Never hallucinate information.

    - Use only verified information from your knowledge sources or the
    connected specialist agents.

    ```

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image11.png)

11. Select **Settings** to update the agent’s settings.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image12.png)

12. Under **Knowledge**, **disable** **Allow ungrounded responses** and **Use information from the web** options and then select **Save**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image13.png)

13. Once the changes are saved, close the Settings pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image14.png)

14. Back in the Overview page of the agent, select **+ Add knowledge**.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image15.png)

15. On the Add Knowledge window, click **select to browse** and upload the files.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image16.png)

16. Select all the files under **C:\Lab Files\MCS Agent** and click **Open**.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image17.png)

17. In the next screen, select **Add to agent**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image18.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image19.png)

18. Ensure that the added documents change to **Ready** state.

    >[!Note] It may take up to 10 minutes for the status to change to "Ready".

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image20.png)

    You have successfully created and configured the Copilot Studio agent and grounded it with relevant knowledge sources to handle customer support and policy-related queries.


### Task 2: Test the agent

In this task, you will test the agent to validate that it correctly retrieves and responds using the configured knowledge sources.

1. Select the Test pane from the top right.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image21.png)

2. Enter the following prompt in the prompt field:

    `How long does delivery take to metro cities?`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image22.png)

3. You can see that the agent replies from the added knowledge source.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image23.png)

4. Try another prompt as below and observe the response

    `Can I return a product after 7 days?`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image24.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image25.png)

    You have verified that the agent can accurately respond to user queries using its knowledge base, ensuring reliable and grounded interactions.

    You have successfully built the foundational Copilot Studio agent that serves as the orchestrator for customer interactions.


## Exercise 2: Create Fabric Data Agent

In this exercise, you will further enhance the solution by introducing a Fabric Data Agent to provide real-time insights from structured business data.

### Task 1: Create Lakehouse and load data

In this task, you will create a Fabric workspace and Lakehouse, and load structured datasets required for operational insights.

1. In the new Tab, enter the following URL to navigate to the Microsoft Fabric portal.

    +++https://app.fabric.microsoft.com+++

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image65.png)

2. Select **+ New Workspace**.

    ![](./media/pp3.png)

    **Note:** The screenshots provided in this lab guide may differ slightly from the actual interface due to ongoing product updates and UI changes. Some labels, layouts, or options may vary. Please refer to the latest available interface and follow the equivalent steps to complete the tasks.

3. Enter the name of the workspace as +++fabws@lab.LabInstance.Id+++ and select **Apply**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image67.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image68.png)

4. Select **+ New item** -\> **Lakehouse** to add a Lakehouse.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image69.png)

    ![A screenshot of a search engine Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image70.png)

5. Enter the Lakehouse name as +++lh@lab.LabInstance.Id+++ and select **Create**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image71.png)

6. Select **Upload files**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image72.png)

7. Navigate to **C:\Lab Files\Fabric Data Agent**, select all the csv files under it and click **Open**. Then select **Upload**.

    ![A screenshot of a computer screen Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image73.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image74.png)

8. Close the pane once all the files are uploaded.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image75.png)

9. Select the 3 dots next to the **customer** file, select **Load to Tables** -\> **New table**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image76.png)

10. Select **Load** in the **Load file to new table** modal.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image77.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image78.png)

11. Ensure that the data is loaded as table.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image79.png)

12. **Repeat** the **steps 9-11** for the other files as well to load the **products**, **orders** and **inventory** tables.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image80.png)

    You have successfully created the Lakehouse and loaded structured data, enabling data-driven capabilities for your solution.


### Task 2: Create Fabric Data Agent

In this task, you will create the **TrailOps Analyst** Fabric Data Agent and configure it to answer queries based on structured data.

1. From the left pane, select the **Workspace** and select **+ New item**.

    ![](./media/pp4.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image81.png)

2. Select **Data agent** from the list to create a new Fabric Data Agent.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image82.png)

3. Enter the name as +++TrailOpsAnalyst+++ and select **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image83.png)

4. Once the agent is created, a data source needs to be added to it. Select **Add a data source**.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image84.png)

5. Select the Lakehouse +++lh@lab.LabInstance.Id+++ and select **Add**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image85.png)

6. **Select** all the four **tables** from the left pane.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image86.png)

7. Select **Setup** -\> **Instructions** and add the below instructions to the agent.

    `You are TrailOps Analyst, a data specialist for retail operations. Your responsibilities: - Answer queries using structured data such as orders, inventory, customers, and shipments. - Provide accurate, concise, and data-backed responses. - Perform aggregations, summaries, and filtering when needed. Guidelines: - Only answer based on available data. - If data is not available, say so clearly. - Do not answer product recommendations or policy-related questions. - Focus on insights, trends, and real-time operational data.`

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image87.png)

8. Test the agent with the below question and observe that the agent replies based on the data in the lakehouse.

    `Which products are low in stock?`

    ![A screenshot of a computer screen Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image88.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image89.png)

9. Select **Publish** to publish the agent.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image90.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image91.png)

    You have successfully created and configured the Fabric Data Agent to provide insights based on business data.


### Task 3: Add Fabric Data Agent to the Copilot Studio agent

In this task, you will integrate the Fabric Data Agent with the Copilot Studio agent to enable real-time data-driven responses.

1. In the Copilot studio, Select **Agents** tab from the **TrailAssist Concierge** agent in Copilot Studio.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image92.png)

2. Select **+ Add an agent**, **Connect to an external agent** -\> **Microsoft Fabric**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image93.png)

3. **Create new connection** to establish connection with Fabric.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image94.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image95.png)

4. Select **Create** to proceed.

    ![A screen shot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image96.png)

5. Follow the prompts to add the **TrailOpsAnalyst** agent to the Copilot Studio agent.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image97.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image98.png)

6. Enter the below description and select **Add and configure**. +++A data-driven AI agent that provides real-time insights on orders, inventory, customer activity, and operational metrics using structured data from Fabric Lakehouse.+++

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image99.png)

    You have successfully integrated the Fabric Data Agent, enabling the Copilot Studio agent to access real-time operational insights.


### Task 4: Test the agent

In this task, you will test the end-to-end solution to validate that the Copilot Studio agent orchestrates across all connected agents.

1. Select the **Test** pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image100.png)

2. Enter `Show the recent orders` and click **Send**. **Allow** connection for the first time to proceed.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image101.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image102.png)

3. Navigate to the **Activity** tab to view the result. You can also see that the agent has internally called the **Fabric Data Agent** to answer the question.

    ![](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image103.png)

4. Send **Which products are low in stock?** questions in the Test pane and see the output coming from the Fabric Data agent.

    ![A screenshot of a chat Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image104.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/MsIQ-cplt-agntsfrntr/refs/heads/main/Lab%20Guides/Lab%2014/media/image105.png)

    The Copilot Studio base agent now orchestrates the request to the Foundry or Fabric agents or answers itself based on the type of the question and the purpose of the agent.

    You have validated that the Copilot Studio agent can intelligently route queries and orchestrate responses across multiple specialized agents.

    You have successfully completed the multi-agent architecture by adding a data-driven agent, enabling real-time insights and advanced orchestration.


## Summary:

In this lab, you created the **Retail Assistant**, a modern AI solution for an outdoor retail company. You began by building a Copilot Studio agent that serves as the primary customer interface for handling support and policy-related queries. You then extended its capabilities by integrating a specialized product expert agent built using Fabric Data Agent to enable real-time insights from structured business data such as orders and inventory.

Now, you will have implemented a fully functional multi-agent system that demonstrates orchestration, specialization, and data-driven intelligence.

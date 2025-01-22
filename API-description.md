# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The task management Web API offers different functionalities to help the users/teams manage all their tasks and time schedule, and more importantly, complete their tasks on-time. All the tasks are accessible to anyone in the company, but tasks can only be created by providing the credentials of a registered user. 

This API could potentially exist, for example, as a part of some company's project management system or some schools group project management system where it is responsible for offering features to help complete all the needed tasks and projects on-time. For example, a certain team or a certain group could include their own task management window managed by the task management Web API.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: Our API permits users to create, monitor and mark tasks completed. Our task management forum/board contains a list of groups on the left panel. The forum/board can contain 0 or more groups. When a group from the left panel is selected, it monitoring/task panel shows all the tasks the group still has to complete. The panel can contain 0 or more tasks. Users can create tasks or mark tasks completed under their own group/in the groups where they belong. A user has a profile, basic information and all the groups where they belong. The user history contains all the tasks the user is assigned to/belong to. 

![image](https://github.com/user-attachments/assets/87761013-59b9-4641-9643-4ea369c65c8c)
Diagram of the relations, we are not quite sure if we did this correctly, but this helped us to get an idea of what to do maybe

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 

**Client:**
For example, some project management dashboard web application that could allow different users to manage their tasks visually and to collaborate with their teameffectively with our Web API. The dashboard could communicate with our API to provide all the real-time updates and functionalities, like displaying a list of the groups in the left panel, showing tasks for the selected group, allowing users to create new tasks, enabling users to mark tasks completed and possibly also viewing the task history of the user. The client could use our API to fetch all the groups, tasks and user information - and to create tasks, mark tasks completed and viewing the users information.

**Service:**
Maybe some automated task notification system could use our API to monitor the status of all the tasks and send alerts to users that are part of a certain group or tagged to a certain task when the deadlines etc. are approaching or something like that. So the functionalities could be like sending reminders to users about tasks approaching their deadlines, notifying the user groups when a new task is created or assigned to them or informing the users about overdue tasks or when tasks are marked completed by other group members. The service could use the API by fetching all the pending tasks, group tasks, user details and all theupdates related to all the tasks. 

![image](https://github.com/user-attachments/assets/5c4213d7-2728-4bb1-92b9-bcb0f1ac1938)
An image of how the client interface could potentially look like

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---


:pencil2: Other similar API we found: [Google Tasks API](https://developers.google.com/tasks/reference/rest)
Usage of the Google Tasks API (client example): [Google Tasks API example in TypeScript for Browser](https://github.com/Maxim-Mazurok/google-tasks-api-ts-example)

The Google Tasks API, provides functionalities for managing tasks and different task lists. It allows CRUD operations and uses standard HTTP methods over a RESTful interface, so it is classified as CRUD REST API. It supports create, read, update and delete operations and uses standard HTTP methods like GET, POST, PUT, PATCH, and DELETE operations. This API should be quite easy to integrate and be quite universally accessible. 

The functionalities of the Google Tasks API:
* users can create, retrieve, update and delete tasks
* this API can be integrated seamlessly with Google's other services (Google Calendar, Google Assistant, for example)
* should be secure and ensure that operations are protected and each request is authenticated properly

Example client usage of this API is for example [Google Tasks API example in TypeScript for Browser](https://github.com/Maxim-Mazurok/google-tasks-api-ts-example) which has basic operations such as task creation and retriecval directly within a web browser. The client is utilizing TypeScript to interact with the Google Tasks API.

---

## Use of AI

---

:pencil: We used ChatGPT (the free model) as a "tutor" for us when we needed it. We completed all the tasks first by ourselves, but then we asked from ChatGPT if we are on the right track regarding to the instructions for each task if we felt unsure or lost. We did not ask it to directly generate answers to each task and just copy paste everything it says. 

We also asked ChatGPT to summarize long documentations we found so it was a bit easier for us to find out that which API is classified as what etc.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Setting up the environment|Hanna Malinen, Petra Vaaraniemi|2h| 
|Overview|Hanna Malinen, Petra Vaaraniemi|0,5h| 
|Main concepts and relations|Hanna Malinen, Petra Vaaraniemi|0,5h| 
|API uses|Hanna Malinen, Petra Vaaraniemi|0,5h| 
|Related work|Hanna Malinen, Petra Vaaraniemi|0,5h| 
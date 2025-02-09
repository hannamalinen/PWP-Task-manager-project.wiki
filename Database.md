# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|**Users**|||This model represents the users in the system|||
|id|integer|primary key|unique identifier for user|unique|| 
|name|string|can't be null|full name of the user|not unique|| 
|email|string|can't be null|email of the user|unique|| 
|password|string|can't be null|password of the user|not unique|| 
|**Group**|||This model represents the groups in the system, groups include different users||| 
|id|integer|primary key|unique identifier for group|unique|| 
|name|string|can't be null|name of the group|not unique||
|**UserGroup**|||This model represents all the rights etc users have in our system||| 
|id|integer|primary key|unique identifier for user group|unique|| 
|user_id|integer|foreign key|the ID of user|unique|| 
|group_id|integer|foreign key|the ID of group the user is assigned to|unique|| 
|role|string|can't be null|role of the user, e.g. user vs admin or read only|not unique|| 
|**Task**|||Task containing stuff that needs to be done||| 
|id|integer|primary key|unique identifier for task|unique|| 
|description|text|can't be null|description of the task|not unique|| 
|status|integer|-|status of the task: completed/not completed|not unique|| 
|title|string|can't be null|title of the task|not unique||
|usergroup_id|integer|foreign key|usergroup id, tells which group the task is assigned to|unique||
|deadline|date|can be null|the deadline when the task should be completed|not unique||
|created_at|datetime|can be null|when the task is created|not unique||
|updated_at|datetime|can be null|when the task was updated the last time|not unique||
|user_id|integer|foreign key|the user id of the user this task was assigned to|unique||
|||||||


:pencil2: *Do not forget to include a diagram presenting the relations*
![image](https://github.com/user-attachments/assets/4721c030-8d21-44b1-aea6-75a9a463f7a1)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We have used Free Student version of GitHub Copilot in our code editor while doing this task. We have asked help from Copilot to do the ONDELETE behavior and how to integrate that to our project. We also asked all the CURL commands to properly test our project in our computers. Copilot is also suggests lines of code when we start typing in the editor, sometimes we accepted the lines and went with the flow. Also, Copilot helped us with errors with datetime module, Copilot gave us this code snippet:

deadline = datetime.strptime(request.json["deadline"], '%Y-%m-%dT%H:%M:%S')
created_at = datetime.strptime(request.json["created_at"], '%Y-%m-%dT%H:%M:%S')
updated_at = datetime.strptime(request.json["updated_at"], '%Y-%m-%dT%H:%M:%S')

and we used that since we had no idea how to do that by ourselves.

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database Design|Hanna Malinen, Anna Vaara, Petra Vaaraniemi, Oona Holma|2.5h| 
|Database Implementation|Hanna Malinen, Anna Vaara, Petra Vaaraniemi, Oona Holma|8h| 
|||| 
|||| 
|||| 
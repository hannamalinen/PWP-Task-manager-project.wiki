# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---


Anna Vaara

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed




</bloquote>

</details>

---

API DESIGN
Maybe I would add some features more, like use the many-to-many databases more. Right now we have the many-to-many in UserGroup, but we could utilize that much more. For example, we only assign a task for group, but to improve this more, we could assign tasks for specific user in a group. That would make the API more complex and better. Also, there could be a user identification -> the api works in certain users perspective, and the different tools and others scales based on that. For example, the user has more rights and can edit and delete tasks when they are admin, than when the role is only a member. Overall, this feature would need much more time and changes to the databases. When thinking about the tasks, it has a join to the usergroup, but it's not used. These are features we decided not to do, because we started to run out of time.


AUTHENTICATION
Now, there is none authentication for the user. If developing this further, this would be needed. Open page is not safe to use and everyone can access and modify the tasks.

CLIENT
The client pages could be clearer and have a smoother flow between. The pages could be more specific, so it is easier to navigate between them. Main page could have more features, now it just shows the group names. User can choose preferred theme, which is nice add to our client. 

Our client does not update automatically when editing/deleting tasks, so fixing that would improve our client a much.

HYPERMEDIA
We did not implement the hypermedia, which could ease our process when implementing the client. Hypermedia makes the API more flexible and we would not need to put all addresses separately. Now, without it, the changes in code can easily break our system.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

Now it would be much easier to start the process, when having some knowledge of this. The process was a bit rocky, when learning something new and trying to implement that in the same time. I would start from having a very clear idea of the implementation, like what models do I have, how they discuss with each other and making the API more flexible?

Also, really important is to divide the work between each other clearly - now it was hard to proceed with tasks, if someone did one detail and it was not ready, others could not do a much. Maybe own branch to everyone would make the project more effective. Also, we did first in very ineffective way the projects - one did the project and shared the screen, and others view the screen and watches what is happening. 

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

Hardest:
We encountered some difficulties in the models implementation. The many-to-many relationship as earlier mentioned, confused us many times. I am not sure if I recall right, that there was one example in the second exercise and not much examples later, only about the one-to-one/one-to-many databases.



Easiest part was to implement the client.
---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

Because almost everything was new to me, sometimes it was hard to recognize if it is the lack of knowledge, or lack of instructions. I do not know if some assignments expected prior knowledge (I am not referring to programming languages etc), but sometimes I felt really stupid with the instructions. For example, the hypermedia part was really hard to understand, plus there wasn't much information or help on that in internet. Also, that part kind of felt stiff, I think that the database exercises were well informed and had all the needed information in there. Api implementation part was also clear!

I really liked how the grading criteria was easily seen and it helped the process to do right things to our project. I think the grading sessions were so important. Because all of us did this the first time, we simply did not have knowledge of this topic. When we get comments and improvement ideas, it motivates to continue and make the project even better.

Myself, I did not take a big part of the authentication part (where we used pouta), but I definitely understood that it was really though to get working. Plus, I don't have idea how we should add that part to our project. It kinda felt really separated from earlier exercises? 

I think that the first three exercises really complimented each other. When I am thinking those in retrospect, those worked well, because we (should) have had a "clear" idea what our database model is and start building that vision.

The F2F meetings were really good and I really liked them. We could ask if something was unclear, rather than reading afeedback and misunderstanding everything. 

Overall, I think that this course gave me a good idea of backend & frontend implementation, and I definitely can use this information later on my studies :) When implementing the client, everything started to make sense, and it was delightful to see everything working :)

About AI use, at the same time some courses encourage to use as much AI as possible to make more complex systems, and others doesn't. I understand that we need to know what we are doing, but sometimes it feels a bit outdated to have this strict pov.

---

## Use of AI

---

I have used the Microsoft Copilot in assignments and especially in the last task, where deploying the client. Also I prompted how I should implement certain parts and especially when generating tests for our api and models. When trying to implement the hypermedia part, I asked a lot from copilot, but it did not know how to implement it. I do not know how would I manage this course without copilot.

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|Doing tests||8h| 
|Reflection and feedback||1h 15min| 
|Implementing the client|24h|| 
|Using linting tools|4h|| 
|Models update||10h| 
|last deliverable||35h| 
|database update||8h| 

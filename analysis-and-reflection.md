# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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
We currently have three converters for warehouse, item, and location. 
A stock converter is a bit more complicated as it consists of two primary keys item_id and warehouse_id. Therefore we originally avoided writing a converter for it. This caused us lots of extra work & complexity down the line.
If we continue to work on this project this should be changed.

Some functionality in the client (for example qr code reading & generating) is only implemented in a dummy fashion as we use curses and can not directly display/upload images in this interface.
One could consider writing a mobile app with a GUI to use in handheld devices instead.

As the swagger documentation is in external files, extending them is more effort and the quality is likely to degrade long-term. 
For us, this worked well as we kept the main code cleaner / sparser.
For continued work, it might make sense to include the swagger documentation directly in the code so it can be modified simultaneously with code changes.  

Reading QR codes is surprisingly computationally complex, at least with the chosen library.
It usually takes 5-15 seconds to get a response.
It could make sense to outsource the QR code reader to an external server to not block the auxiliary API.
This could be done with RabbitMQ.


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

A consistent resource identification would be useful, mostly we use IDs but since these are numerical without meaning, we also implemented names for items. This was very confusing at times.
In retrospect, we would use the ID for every resource as a primary key/identification but also have a readable unique name for every class to be displayed in URLs.

We also made the mistake of having a high number of resource classes causing a lot of redundant work.
Slightly altering the project to include fewer resources would have given us more time to focus on more complex features.
Additionally, the topic that we chose was very similar to the running example. 
This was because we chose our topic before knowing the example topic.
Therefore we also had to make sure to differentiate ourselves from the example project to avoid being too similar which caused extra work. 

A more robust authentication mechanism would be more beneficial. The current one perhaps was too simplistic for what we wanted to do. In retrospect, I would pay more attention to it in the beginning of the project. Because in this case, the code base became large and complex with multiple resources, extremely thorough test cases etc... and so the implementation for it lagged behind and was not able to catch up.

Four resources, such as Stock Item Collection, were also created to filter certain collections, in this case, all stock that contains a certain item.
In retrospect, it makes more sense to achieve this with query parameters rather than four new resource classes.

We the name "Catalogue" for a resource that would more accurately described as "Catalogue_Entry", this was very confusing and we tried to fix it but did not managed to be consistent in the end reverting back to catalogue to avoid major refactoring. 

At some point we also started using Trello as a task board, this made cooperation much smoother. We should have done this earlier. 

Documenting the API using separate yaml files was quite time-consuming and repetitive. If we had to maintain documentation for a real API, modular swaggering might have been a better choice.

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
Converters were very confusing in the beginning as well as how all the files and folders in the project should be set up and how they work together.
Foreign key references as well as how to create constraints were also difficult to grasp.
Hypermedia, especially the API entry point, profiles, namespaces, and link-relations static file were also exotic at first.
Creating the client interface was also difficult.
First, we tried a standard CLI but quickly noticed that this would be very inconvenient to use.
While better, CURSE was not a library any of us were familiar with and therefore needed some initial time investment. 

The database and API implementation on the other hand were quite straightforward except for classes that have two primary keys such as stock.
Implementing the auxiliary client went surprisingly well, though correctly using hypermedia relations seemed impossible at some points.

While developing the client, we realized the mason controls we implemented in the API did not cover the cases we needed for the functionality of modifying stock and items. This resulted in some hard coded client functions. With more foresight about what we wanted the client was going to accomplish, we could have implemented more useful mason controls for making changes to stock and items.

The authentication system proved to be more complex than initially thought and its usage was stopped. The current one was used directly from the love-lace materials. As the code base grew and became more complex, it became harder to add authentication mechanism to the resources and its implementation started lagging behind. Also, the mechanism kept breaking at random runs and we were not able to figure out why that was.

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
Hypermedia was very confusing for a long time before having extensively worked with it.
This was especially annoying in the example project that we frequently used for guidance, as without understanding hypermedia the inclusion of it makes everything harder to follow.
Maybe it would be possible to have release tags for the example project in GitHub for each deadline showing how the project could roughly look at that stage.

The ratio of credits to effort is very high. Maybe it would be possible to cut out some content, for example further reduce the client, auxiliary API, and leave out RabbitMQ.
It was one of the first projects to start last period and one of the last to end this period. This makes it "drag" on for quite some time.
It might make sense to reduce the time and expectations for certain deadlines and have them end sooner. Also, a bit more clarity in the grading criteria for each deadline would help a-lot. Even though the current descriptions are helpful and clarify most things, there were some instances where things were slightly vague and relied on how we interpreted the text presented.
Also having the meetings with the teacher earlier after each deadline would be very helpful.

The exercises are nice and force you to learn a lot if you want to complete them.
Only rarely were they a bit frustrating when it was unclear what was required and multiple submissions were required before something passed.

The exercise sessions where students could attend for help were probably intentionally a few days before the deadline, but I felt that they could have been closer to the submission date to avoid a flood of discord messages asking for help. Maybe reworking the submission dates for exercises and deliverables could help.

While Discord was very nice to ask questions, it is not a reliable method of communication for most. 
Would be nice if important information such as a canceled lecture would also be communicated via email.

Tuudo was also unreliable for some of the lecture dates and locations.

While I enjoyed the rabbitMQ exercise, but I don't think it helped much to learn about the client implementation.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wrote first version|Connor Reed|1.5h| 
|Added own thoughs|Rest|0.5h| 
|Added updated answer to deadlines|Connor Reed|1h| 
|Added comments and submitted DL4 update in Lovelace|Alexis Chambers|1h| 
|Added Comments| Talha Zeeshan | 1hr |
|Resolved comments from DL1,2,3| Khalil Chakal | 1hr |
 

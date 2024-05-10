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
We currently have and use three converters for warehouse, item, and location. A stock converter is a bit more complicated as it consists of two primary keys item_id and warehouse_id. Therefore we originally avoided writing a converter for it. This caused us lots of extra work & complexity down the line.
If we continued to work on this project this should be changed.

Some functionality in the client (for example qr code reading & generating) is only implemented in a dummy fashion as we use curses and can not directly display / upload images in this interface.
To actually be able to use this in handheld devices one could consider writing a mobile app with a GUI.

As the swagger documentation is in external files extending them is more effort and the quality is likely to degrade long-term. 
For us this worked well as we kept the main code cleaner / sparser but for continued work it might make sense to include the swagger documentation directly in the code so it can be modified at the same time. 

Reading QR codes is surprisingly computationally complex, at least with the chosen library.
It usually takes 5-15 seconds to get a response.
It could make senses to perform the qr-code upload and reading on an external server with to not block the auxilery API.
This could for example be done with RabbitMQ.

- location could be part of warehouse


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

A consistent resource identification would be useful, mostly we use IDs but since these are numerical without meaning we also implemented names for items. 
In retrospect, we would use the ID for every resource as a primary key / identification but also have a readable unique name for every class to be displayed in URLs etc.

-less resource classes


-filters with query parameters instead of new classes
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
Converters were confusing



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

That the example project contained hypermedia before we knew what hypermedia is was also very confusing.
Maybe it would be possible to have release tags for each deadline how the project should look?
---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wrost first version|Connor Reed|1.5h| 
|Added own thoughs|Rest|0.5h| 
|||| 
|||| 
|||| 

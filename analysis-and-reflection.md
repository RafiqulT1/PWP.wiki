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

We may

The current client is a simplified command line client, and we would have preferred to implement a graphical user interface (GUI) client with HTML and JavaScript. This is the most important area of improvement for the client. The GUI client would enable for example the visualization of available room information from a response to a GET request, dynamic generation of forms from hypermedia schemas for POST requests such as creating a new booking, and an user-friendly front-end with tabs for different client-side actions.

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

The idea of our project would not change significantly even if we started the project now. At the beginning our level of knowledge in web development was low, but with an increased amount of knowledge the structure of our API would remain the same. The functionalities of our API are intended to follow the principles of similar commercial APIs although such APIs are of course much more sophisticated in terms of information security for example.

Regarding the functionalities of our API, we would maybe modify it to be more like an ideal open API intended for the search of hotels and rooms, providing mostly general information related to hotel bookings such as room rates and availability. Our current API also provides CRUD operations for managing bookings, which is something that similar commercial APIs also seem to do. However, this also requires extensive authentication and information security in practice as access to booking details will always need to be controlled.

Another way to look at what a hotel booking assistant API is that it could only be a tool for clients and services to access general hotel and room information in a streamlined manner. The shortcoming of such an API would be that it does not provide functionalities for managing bookings, and that would need to be done elsewhere. Examples of both kinds of hotel booking assistant APIs can be found, indicating that there is probably demand for both in practical applications.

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

In the beginning of the course, the primary definition of an API was somewhat vague to all of us. It was therefore a bit difficult to formulate the concept of our API before the first deadline. However, the advice and clarification provided in the first meeting was helpful and afterwards we managed to plan the concept of our API. The basic implementation, including the database and the resources without hypermedia, was relatively straightforward to complete. In the database and basic resource implementation, we followed the material from the corresponding exercises. These exercises provided a strong basis for completing the basic implementation. To summarize, the first three parts of the course project appeared to be relatively easy to complete.

However, the same cannot be stated about the following fourth and fifth parts of the course project. These parts included the hypermedia implementation and the client. At first, the hypermedia implementation did not seem like it would result in significant modifications to the original API. However, the changes required were much greater as the hypermedia needed to be created for practically all resources and responses of the API. Apart from the fundamental business logic of the API, the final version with hypermedia does not have that much in common with the one we had before the hypermedia implementation. Even though our API is not that complicated, hypermedia implementation felt rather challenging based on the example provided in the Exercise. Moreover, it can also be said that completing the hypermedia exercise did not help as much in comparison with the previous exercises. In other words, the software generated in the database and basic implementation exercises was much easier to convert into source code for our own API.

Overall, we are inclined to think that when the basic implementation already required quite a lot of knowledge that none of us had previously, the hypermedia implementation appeared a bit overwhelming for quite some time. Getting started with it was probably the greatest challenge. Afterwards, it became evident to us that hypermedia is intended to help the client traverse the API in practice and reduce the amount of hard coding in clients that would utilize our API. After finalizing the hypermedia implementation, time was unfortunately quite limited for finishing the client. Therefore, it would be unreasonable to say whether the client implementation felt easy or difficult in practice. However, it can be said that we had to abandon our original idea of a graphical user interface (GUI) client and instead write a basic command line client for our API due to a lack of time. Moreover, we decided immediately after the fourth deadline that implementing an auxiliary service would be out of the question, considering the work needed for finalizing the API and writing the client.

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

We think that the structure of the course is great overall. It can be said that a practically oriented course project combined with similarly practical exercises is probably the best learning method for this course. In the beginning of the course, related theoretical aspects of web development and APIs were also considered briefly, but with enough detail to get started with the practical work. The duration of the course is one semester, which in our opinion is not necessarily a shortcoming, but not always a benefit either. The obvious benefit of the longer duration is that there is an increased amount of time to study the fundamentals required in developing an API with little previous knowledge. However, with other overlapping courses and possible work duties as well, the increased amount of time is often not utilized. In other words, more urgent tasks from other studies and work needed to be preferred at the cost of having less time for this course. This is a time management issue and not necessarily related to the content of the course, but a longer duration does not always convert into better results in project-oriented work. One of the problems resulting from this is that returning to the project after a week or two requires additional effort regardless of how well it is documented. Could the course duration be shorter with deadlines closer to each other?

Considering the beginning of the course and the work included in the first three deadlines, we would say that all students can comprehend the tasks and come up with a working API at that point. However, we think that the work included in the fourth and fifth deadlines is probably where previous experience of web development would have been of great help. The hypermedia part seemed rather abstract, and it resulted in big changes to the basic version of at least our API. Furthermore, developing a GUI client with HTML and JavaScript cannot be done in a relatively short period of time without understanding the fundamentals of dynamic content rendering and other front-end concepts first. In conclusion, we would like to say that the later parts of the project could maybe be adjusted slightly based on insights from those that are not familiar with web development at the beginning of the course. Developing a RESTful API, a client, and an auxiliary service is probably a great learning experience, but since the aim of the course is to design, implement, test, and document an API, isn't this fulfilled already with the API itself?

The work effort required for each deadline seemed to increase gradually towards the end of course. In other words, the work was relatively easy to complete for the first, second, and third deadlines. However, the fourth and fifth deadlines required much more work not only because of the work they consisted of, but also because of the modifications that had to be made based on the feedback given in the previous meetings. Perhaps this is also the intended way of proceeding with the project, but the light work at the beginning of the course may result in a misleading perception of the demands of this course. To prevent the workload from increasing too much, the course personnel could consider adjusting the minimum API requirements and the scheduling. Students want to be ambitious and proposing a bare-bones API with just a few functionalities feels unconvincing from the perspective of a student. However, that is the best approach for this course in terms of workload, and such APIs can also be finalized well within the duration of the course. Regarding scheduling, the first two deadlines and the corresponding feedback sessions could possibly be advanced.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Writing | Piyumi Weebadu Arachchige | 2h |
| Writing | Julius Norrena | 2h |
| Writing | Rafiqul Talukder | 2h |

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

The Hotel Booking Assistant RESTful API offers number of features for handling reservations of a hotel. This RESTful API facilitates smooth communication between the client and the server, which helps to implement various reservation related functionalities. Using this API users will be able to search for rooms and availabilities, as well create, modify, and cancel bookings. Viewing all the existing booking details as well as viewing specific booking details based on IDs is also possible. The API has distinct endpoints for each operation and follows RESTful principles. It requires API keys for authentication and runs in a secure environment.
 
This API is suitable solution for travel and hospitality industry stakeholders. It was created in response to full fill the growing need for standardized hotel reservation systems and make the reservation process easier for developers, companies, and business owner. The API is ready to serve as the backend system for any hotel booking application and can be seamlessly integrate into any larger web project.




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

The primary features of this API includes Search Availability, Create Booking, Modify Booking, Cancel Booking, View Booking List, View Booking and more.

* Search Availability:

Users can check room availability for specific date, using different search criteria such as check-in and check-out dates, the number of guests are coming to stay etc. The API may respond with a list of available rooms, establishing a one-to-many relationship between search requests and available rooms.

* Create Booking:

Users can use Create Booking functionality to start the hotel room booking process by providing mandatory essential details such as guest information, room preferences etc. A booking is a singular entity tied to a specific user, indicating a one-to-one relationship between a user and a booking.

* Modify Booking:

This feature allows users to modify an existing booking data for example modifying the number of guests, dates and room type etc. A booking can undergo multiple modifications, creating a one-to-many relationship between a booking and its modifications.

* Cancel Booking:

Only authorized users will only be allowed to use this function. The authorized users can use this function to perform booking cancellations. A booking, once canceled, enters a state of non-existence, illustrating a one-to-zero-or-one relationship between a booking and its cancellation status.

* View Booking List:

Authorized users will be able to call for comprehensive list of booking and view key details of the bookings such as booking IDs, guest names, check-in and check-out dates etc. The API responds with a collection of bookings, establishing a one-to-many relationship between a user's request and the resulting list of bookings.

* View Booking:

This function will allow users to view details of a particular booking. Each booking has a unique identifier, creating a one-to-one relationship between a booking and its detailed view.

The basic architecture of our project is as follows. 

![Basic architecture](https://github.com/RafiqulT1/PWP/blob/main/images/diagram.jpg)

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

A travel agency providing hotel booking services to its customers would certainly be a potential user of our API. For such a client, our API provides possibilities to manage hotel reservations and bookings in a centralized manner. The API would serve both the customers of the travel agency and the personnel working for it in different ways. The customers of the agency would utilize the API through the client to book accommodation, while the personnel working for the agency would utilize the API to manage their business operations. Examples of similar APIs described in *Related work* indicate that the users of such APIs would indeed be mostly travel agencies.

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

An obvious example of a similar, but of course a much more sophisticated API is the *Hotels.com* API. It is a commercialized REST API that can be utilized by travel application developers for purposes related to hotel booking management. It provides an extensive accommodation database with price and availability information that can be used by clients providing their own services such as hotel reservations. The *Hotels.com* service utilizes this API, but apparently, other accepted clients may utilize it as well. It seems that the booking management and reservation process is provided by the client (e.g. *Hotels.com*), not the API itself. Needless to say, this API is a refined commercial product and therefore not directly comparable to the expected result of this project.

Another, a bit more relevant example considering the planned functionalities of our API is the Travelport JSON Hotel API. It is a commercialized REST API that can be utilized by other developers to generate applications with practically all the essential functionalities required in the management of hotel bookings. These functionalities include search of hotels based on location, availability requests, and the management of bookings including the creation, reading, modification and cancellation of reservations. The API is used for example by the online travel agents Atrápalo and Skylord.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Overview; Main concepts and relations | Rafiqul Talukder | 3.5h | 
| Main concepts and relations | Piyumi Weebadu Arachchige | 2h | 
| API uses; Related work | Julius Norrena | 3h |  
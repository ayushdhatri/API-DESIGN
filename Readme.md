We will learn how to do api design:

##################### What Makes an API Well Designed? ##########################

-> The api should be easily readable by the clients or developers.

-> API should have proper contract which includes request, response and proper status code indicating
the action.

-> API should handle the error gracefully.

-> API should be secure meaning it should protect the backend from malicious user by implementing rate limiting
, authentication and authorization

-> API can change without unnecessarily breaking existing clients.

-> Good API design has a direct impact on the quality of a software system.

-> It makes APIs easier to understand, reduces coupling between components, enables teams to work independently, and supports long-term maintainability.

-> It also affects performance, reliability, security, and the ability to evolve software without breaking existing integrations.

-> The most important principle is that an API should be designed around the needs of its consumers, not simply around the internal structure of the backend.

->A good API makes common operations straightforward, handles failures predictably, and provides a stable contract that developers can depend on.

############################################## END #######################################################


<---------------- Difference between SDK API, LIBRARY ------------------------->
APIs, SDKs, and libraries are related but distinct concepts.

An API defines how software components interact. A library provides reusable code that applications can call. An SDK provides tools, libraries, and abstractions to simplify development or integration with a particular platform or service.

A library exposes APIs, and an SDK often includes libraries that communicate with external APIs.

When integrating third-party services, SDKs can reduce complexity, while direct API calls may offer more flexibility and fewer dependencies.

From an API design perspective, the most important lesson is that a good API should be clear and usable on its own, while an SDK can make that API easier to consume.


<--------------------------- Principles Of Good Api Design --------------------------------->
* Design for the consumers
  - We should always collect the requirement that who is going to use our api and what is the use case
  - Before defining endpoints, identify the API's consumers and their main use cases. A mobile application, internal microservice, and external partner may have different requirements.

* Keep API consistent:
  - Consistency makes APIs easier to learn and use.
  - When developers understand how one resource works, they should be able to predict how similar resources behave.

* Use HTTP Semantics Correctly
  - GET Retrieve a resource
  - POST Create a resource or perform an operation
  - PUT Creates or replace resource at known URI
  - PATCH Updates a specific part of resource
  - DELETE Remove a resource
  
* Make Errors Clear and Actionable

* Design for Reliability and Safe Retries
  - Any method which creates a new resource is not idempotent such as post, patch
  - GET, HEAD, OPTIONS, TRACE, QUERY, PUT, and DELETE  

* Support Efficient Data Access
    - Your api should be paginated.
    - You can also add filter, sorting using queryParams and path variables

* Plan for API Evolution


 <-------------------------------- URL DESIGN RULES -------------------------------->

- Prefer Plural Nouns for Collections
- Try to use plural and to get a specific details always use pathVariables
  - Ex: GET api/v1/books - return the collection of books
  - GET api/v1/books/123 - return book with id 123 if exist
- Use Lowercase Letters and Hyphens
- Use Path Parameters to Identify Resources
  - EX : GET /customers/456
  - GET /orders/789
  - GET /payments/abc123
  - IN URI we are using : GET api/v1/books/{bookId}
- Use Query Parameters for Filtering, Sorting, and Pagination
  - GET /api/v1/books?search=distributed%20system:
    - here %20 is use to represent space( we cannot do like distributed system)
  - GET api/v1/books?category=technology&available=true&sort=price
  - GET api/v1/books?category=technology&available=true&sort=-price
  - GET api/v1/books?category=technology&available=true&sort=price&limit=40&offset=40
- Some operations don't map neatly to standard CRUD operations.
  - For example:
  - Cancel an order.
  - Issue a refund.
  - Publish an article.
  - Resend a verification email
  * Here we need to first check if it's just a status update then in that case we can do:
    * PATCH and just change the status of the order
  * If the cancellation of anything requires business logic then in that case we should 
    * have an endpoint like POST api/v1/orders/123/cancel
  * If your cancellation is a separate entity and have its own lifecycle then in that case
    * POST api/v1/orders/123/cancellations


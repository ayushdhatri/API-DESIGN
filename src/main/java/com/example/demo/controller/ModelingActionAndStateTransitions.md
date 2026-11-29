<------------------------- Modeling Actions and State Transitions --------------------->

When you need to design api's which are not simple CRUD operations around resource, instead 
they define actions like cancel, review, refund....etc

Here we couple of methods to define the api:

If it is a simple update operations which does not requires any business logic, validations, autorization
then in that case, you can use PATCH method:
<======= Approach 1 =============>
- PATCH api/v1/books/123
 BODY {
    status : "cancelled"
}

But consider a scenario where you need validations like check if ordered is already marked for shippment,
or any state then in that case simply updating the status does not work as it requires a lot of steps
and business logic

<=============== Approach 2 =================>
So in that case to define the action of cancellation we do like:

- POST api/v1/orders/123/cancel
- Here it mark the order for cancellation and perform all the side effects


<================ Approach 3 ===================>

Let's model actions as resources

Here whatever action we want to perform that itself is a resource 
like we can have cancellation-request table where each cancellation will have a id 
and consumer can use get api for fetching the status of the order.

Generally when we send the post request it returns you the location of new created resource
which you can do get call to know the status .
The operation is asynchronous or long-running
If an action takes seconds, minutes, or hours to complete, you cannot keep the
HTTP connection open waiting for a response. By creating a resource
(e.g., POST /video-encodes), you immediately return a 201 Created with a Location header.
The client can then use that URI to poll the progress of the encoding job without blocking the system.

This approach is particularly useful when an operation:

- Takes time to complete.
- Requires approval or manual review.
- Needs to be tracked independently.
- Has its own lifecycle or metadata.
- Requires an audit trail.


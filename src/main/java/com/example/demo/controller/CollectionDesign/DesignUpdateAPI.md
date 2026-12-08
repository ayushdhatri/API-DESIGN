###### Design Update API ##########

- You can update specific resource with PUT or PATCH operations.
- You always need to validate the incoming request like checking proper sementics and also business validation.
- You need to respond customer with proper status code.
- When two or more request comes to modify the same resource, you can use optimistic control using versioning or etags.
- Also ensure your updates are idempotent, meaning multiple request should have same result as if they are one single request.
- Lets say customer tries to update two or more field then update should be atomic. This we can enforce at database level.
- PUT Is idempotent, Patch is not.
- 
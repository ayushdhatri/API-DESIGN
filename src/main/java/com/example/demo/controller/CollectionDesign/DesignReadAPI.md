##### How to Design GET API ########
- Note : GET should be safe and idempotent(same request multiple times should have same intended effect as making it once)

##### Reading Resources with GET ########
- HTTP GET method is used to retrieve information about the resources or some specific resource.
- If any resource is not available or missing then in that case we should return a proper response
  - having response code, status and proper message
- To avoid large amount of data transfer we should use techniques like sorting , filtering, pagination.
- We should even try to cache the read api responses so that we don't need to make request again and again ensuring 
  - servers don't get overwhelm
- For example:
  - HTTP/1.1 200 OK
    Cache-Control: public, max-age=300
    ETag: "book-789-v3"
    Content-Type: application/json
  
  - Here you see cache-control : public or private or no-store.
  - public : means user browser, or cdn can cache this reponse and directly server to users.
  - private : means only user browser can cache the response.
  - no-store: means no-one can cache this information.

- Whenever we design any api for resources that are unique to users, then authentication must be taken care.
- For improving performance we can use multiple strategy we learnt in system design.
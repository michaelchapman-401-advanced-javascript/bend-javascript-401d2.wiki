I've decided for this Wiki I am going to write notes on the types of status codes that can be returned from an http request. 

1. 1XX - Clients ignore this header but is an informational message

2. 2XX - The request was successful
  * 202 - accepted
  * 204 - There is no message body in the response
  * 205 - Tells client to reset document view 
  * 206 - The response only contains partial content

3. 3XX - Redirection
  * 301 - The resource is permanently located at a new URL
  * 303 - The resource is temporarily located at a new URL
  * 304 - The resource has not changed and the client should use its cached copy

4. 4XX - Client error
  * 400 - The request was malformed
  * 401 - The request requires authentication
  * 403 - Server has denied access to the resource 
  * 405 - Invalid HTTP verb used
  * 409 - The client is trying to modify a resource that is newer than the client's timestamp

5. 5XX - Server error
  * 501 - The server does not support the requested functionality
  * 503 - Service unavailable 


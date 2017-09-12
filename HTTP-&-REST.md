### REST (Representational State Transfer)
REST is a simple way to organize interactions between independent systems. Every system uses resources(pictures, videos, web pages, etc) *nouns*, with REST, users can get access to these resources. In this model, the HTTP verbs `Get`, `Post`, `Put`, `Delete` are used to retrieve, create, update and delete resources respectively.

### HTTP (Hypertext Transfer Protocol)
HTTP is the protocol that allows for sending documents back and forth on the web.

**Difference between PUT and POST**
- `PUT` is idempotent, `POST` is not
> No matter how many times you send a PUT request, the results will be same.

> Making a POST multiple times may result in multiple resources getting created on the server.
- With `PUT`, you must always specify complete URI of the resource and if you want to update the resource, need to provide the full defined object (can't send a partial object to update partially)

**Difference between GET and POST**
- `GET` is idempotent, `POST` is not
- For retrieving data, we should use `GET`, to add new things to database we use `POST`
- Send limited data with `GET` and it's sent in the *header request URL* (not secure); Send large amount of data with `POST` and it's in *request body* (secure).
- `GET` is cacheable. `POST` is not.

- Definition
> CORS defines a way in which a browser and server can interact to safely determine whether or not to allow the cross-origin request. It allows for more freedom and functionality than purely same-origin requests, but is more secure than simply allowing all cross-origin requests. It is a recommended standard of the W3C (source).

- How it works

CORS works by extending HTTP with a new request header option (Origin) and a corresponding response header option (Access-Control-Allow-Origin). So, in order to use CORS, **the server needs to specify the correct options in HTTP response headers**. Here is an example of CORS options that could be written to an HTTP response header:

```ts
var corsOptions = { 
  "access-control-allow-origin": "*",
  "access-control-allow-methods": "GET, POST, PUT, DELETE, OPTIONS",
  "access-control-allow-headers": "content-type, accept",
  "access-control-max-age": 10
};
```
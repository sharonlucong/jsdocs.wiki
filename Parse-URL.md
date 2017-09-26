#### Difference between `decodeURIComponent` and `decodeURI`
decodeURIComponent will decode URI special markers such as &, ?, #, etc, decodeURI will not.
Example:
- `encodeURIComponent("&")` returns "%26".
- `decodeURIComponent("%26")` returns "&".
- `encodeURI("&")` returns "&".
- `decodeURI("%26")` returns "%26".
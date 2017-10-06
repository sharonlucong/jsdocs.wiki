### Server-side rendering
Server-side rendering is the most common method for displaying information onto the screen. It works by converting HTML files in the server into usable information for the browser. **It doesn’t matter if the new page only has a few items that are different than the current page, the browser will ask for the entire new page and will re-render everything from the ground up.**

- How it works:
  - your browser makes a request to the server that contains the contents of the website.
  - Once the request is done processing, your browser gets back the fully rendered HTML and displays it on the screen. 

- Pros: 
  - On the bright side, server-side rendering is great for SEO. Your content is present before you get it, so search engines are able to index it and crawl it just fine. Something that is not so with client-side rendering. At least not simply.
  - The initial page load is faster.
  - Great for static sites.

- Cons:
  - Frequent server requests.
  - An overall slow page rendering.
  - Full page reloads.
  - Non-rich site interactions.

### Client-side rendering
When developers talk about client-side rendering, they’re talking about rendering content in the browser using JavaScript. So instead of getting all of the content from the HTML document itself, you are getting a bare-bones HTML document with a JavaScript file that will render the rest of the site using the browser.

- Pros:
  - Rich site interactions
  - Fast website rendering after the initial load
  - Great for web applications
  - Robust selection of JavaScript libraries

- Cons:
  - Low SEO if not implemented correctly
  - Initial load might require more time
  - In most cases, requires an external library


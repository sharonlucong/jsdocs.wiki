Accessibility is about whether your website/web application can be used by people with disabilities.

### How to Improve Accessibility

- Use of Color
  - **choices of color**: for people who have color blindness
  - **contrast of color**: ideally 4.5:1 - 7:1 (for standard body text)
- Contextual Links: trying to avoid `click here` or `read more`, use `learn more about xxx` for screen readers
- Alternative Content
  - for example, if we have a video, consider including a transcript of the conversation for users to download or read on the website
- Tab Indexes
  - for example, forms may have checkboxes and rido buttons. someone with a motor disability may not have the control needed for such actions. With a correct Tab Index established a user will be able to cycle through and interact with each form element using simple presses on the keyboard. 
- Use of Alt Attribute
  - benefit screen readers
  - alt text is displayed instead of the image when images have been disbaled
  - good for search engines
```html
<img src= “tropical.png” alt= “Palm trees with the sea and sunset behind”></img>
```
- Access Keys
  - Access Keys are basically keyboard shortcuts that help a keyboard user navigate to certain sections of a website quickly. 
  - known limit: A problem with Access Keys is that there is no universal set of assigned keys that users can expect to be utilised 
```html
<a href="index.html" accesskey="1">Home</a>
```
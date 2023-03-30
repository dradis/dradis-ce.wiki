Architecture
-

All HTML files are located in `app/views/`.

Please also refer to the [Accessibility Guidelines](https://github.com/dradis/dradis-ce/wiki/Accessibility-Guidelines)

Once you have your instance running, navigate to `localhost:3000/project/1/styles` for examples of code snippets.

Code
-

* Use semantic HTML/ERB elements (header, main, section, article, aside, footer, etc).
* Ensure that all DOM IDs are unique. Exercise extra care when building out elements using Rails loops or partials repeatedly loaded via AJAX.
* In order for images to correctly display in both development and production environments, rather than using a standard HTML image tag:
```erb
<img src="/assets/image.png>
```
* Use a rails image tag without the assets directory:
```erb
<%= image_tag 'image.png' %>
```
* When using an anchor tag with a link to direct a user elsewhere, do not use a standard HTML `<a>` tag:
```html
<a href="/some-path/">Click Here</a>
```
Use a rails link tag:
```erb
<%= link_to 'Click Here', some-path %> 
```

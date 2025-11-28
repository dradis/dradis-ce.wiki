This guide outlines our JavaScript conventions and best practices. It's designed to help write consistent, maintainable code.

---

## File Organization

### Directory Structure

All JavaScript files are located in `app/assets/javascripts/` and organized by layout.

**Example layout structure** (`app/assets/javascripts/hera`):

```
app/assets/javascripts/hera/
├── pages/
│   └── [page-specific scripts]
├── modules/
│   └── [reusable component scripts]
├── vendor/
│   └── [third-party libraries]
├── behaviors.js
└── <theme_name>.js
```

### Directory Purposes

#### `/pages`
Contains scripts specific to a single view or page. Code here should only run on its intended page.

**Example:** A script that handles the user profile edit form should live in `pages/`.

#### `/modules`
Contains scripts for reusable components that may appear on multiple pages or multiple times on a single page. Code here should be component-scoped, not page-scoped.

**Example:** A modal component, dropdown menu, or notification banner script belongs in `modules/`.

#### `/vendor`
Contains third-party JavaScript files not written by our team (e.g., Bootstrap, jQuery). Avoid adding new dependencies here without team approval.

#### `behaviors.js`
Contains code used across multiple views within the layout. This is for shared functionality that doesn't fit into a specific module.

#### `<theme_name>.js`
The JavaScript manifest file referenced in HTML that imports all scripts used in the layout.

### Shared Code Across Layouts

If a script is used by multiple layouts (Hera, Application, Setup, etc.), place it in:

```
app/assets/javascripts/shared/
```

---

## Coding Standards

### Dependencies

**Default stance:** We avoid adding new JavaScript dependencies.

- Third-party libraries can introduce unwanted sub-dependencies
- Libraries may become abandoned or unmaintained
- Many libraries are bloated with features we don't need
- Dependencies can create compatibility issues as our codebase evolves

**If you need a dependency:** Make a strong case for it. Discuss with the team to decide the best path forward collectively.

### Element Selection

**Always use data attributes** to select DOM elements.

```javascript
// ✅ Good
const button = document.querySelector('[data-behavior~=button-action]');
```

```javascript
// ❌ Bad
const button = document.querySelector('.button-class');
const button = document.querySelector('#button-id');
const button = document.querySelector('button');
```

**If you find code using CSS classes, IDs, or element types:** Refactor it to use data attributes.

### Language and Syntax

- **Use Vanilla JavaScript** (optionally with jQuery)
- **Do not use CoffeeScript** for any new code

**Converting existing CoffeeScript:**
1. Submit a separate PR that only converts CoffeeScript to Vanilla JS
2. Once merged to `develop`, merge `develop` into your feature branch
3. Add your new Vanilla JS code in a subsequent commit

This separation makes code review significantly easier.

### Code Quality

- **Add descriptive comments** for any code that isn't immediately obvious
- **Avoid inline event handlers** like `onchange`, `onclick`, etc.
- **Use event listeners** instead of inline handlers

```javascript
// ✅ Good
element.addEventListener('click', handleClick);
```

```html
// ❌ Bad
<button onclick="handleClick()">Click me</button>
```

---

## Page-Specific vs Component-Level Code

### Rule of Thumb

- **Code in `/pages`:** Specific to a particular page and should be guarded at the page level
- **Code in `/modules`:** For components that may appear on any number of pages (sometimes multiple times on one page) and should be guarded at the component level

### Page-Level Guards

Use page-level guards to ensure scripts only run on their intended pages.

```javascript
document.addEventListener("turbo:load", function() {
  // Check if we're on the correct page
  if ($('body.<controller_name>.<action_name>').length) {
    // Initialize page-specific functionality
  }
});
```

### Component-Level Guards

Use component-level guards to initialize modules whenever they're present in the DOM.

```javascript
document.addEventListener("turbo:load", function() {
  // Check if the component is present on the page
  if ($('[data-behavior~=component-action').length) {
    // Initialize component-specific functionality
  }
});
```

---

## Working with Turbo

Our application uses [Turbo](https://turbo.hotwired.dev/handbook/introduction) (part of the Hotwire stack) for handling page navigation.

### Use `turbo:load` for Initialization

**Always use** `turbo:load` event listeners instead of:
- `DOMContentLoaded`
- `window.onload`
- jQuery's `$(document).ready()`

```javascript
document.addEventListener("turbo:load", function() {
  // Your initialization code here
});
```

Turbo intercepts link clicks and form submissions to fetch and render pages without full page reloads. The `turbo:load` event fires both on initial page load and after Turbo navigation, ensuring your JavaScript initializes correctly.

### Additional Resources

- [Turbo Handbook](https://turbo.hotwired.dev/handbook/introduction)
- [Turbo Events](https://turbo.hotwired.dev/reference/events)
- [Stimulus Documentation](https://stimulus.hotwired.dev/)

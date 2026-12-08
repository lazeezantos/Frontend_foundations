# Homepage (`task-1`)

## Plan
- Set up a semantic document structure using `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>`.
- Add a clear page title, hero intro, navigation links, featured content, and contact/footer links.
- Include accessible defaults: `<html lang="en">`, descriptive `alt` text on images, and one `<h1>` for the main heading.
- Open external links safely with `target="_blank"` and `rel="noopener noreferrer"`.
- Inspect the rendered page in browser DevTools to check structure, broken links, and missing attributes.

## Questions

### What is the difference between a tag, an element, and an attribute?
A **tag** is the angle-bracket syntax you write, like `<p>` or `</p>`. An **element** is the whole unit the browser builds from it—opening tag, content, and closing tag (or just one tag for void elements). An **attribute** sits inside the opening tag as a `name="value"` pair to configure the element, like `href="https://example.com"`.

### Which void elements did you use, and why do they have no closing tag?
I used `<meta>`, `<link>`, and `<img>` (update this list to match your actual `index.html`). Void elements have no closing tag because HTML defines them as unable to hold child nodes or inner text, so there is nothing to wrap.

### What does `rel="noopener"` protect against?
When a link opens a new tab with `target="_blank"`, `rel="noopener"` stops the new page from accessing `window.opener`. That prevents a malicious or compromised site from redirecting your original tab (reverse tabnabbing) or messing with it. Modern browsers treat `target="_blank"` as `noopener` by default, though writing it explicitly keeps older browsers covered and makes intent clear.

### What can differ between the HTML you wrote and what the Elements panel shows?
The **Elements panel** shows the live **DOM**, not your raw file. Browsers insert missing structural tags (like `<tbody>` inside a `<table>`), auto-fix broken nesting, normalize attribute quotes, decode entities, and reflect any nodes added or changed by JavaScript or extensions.


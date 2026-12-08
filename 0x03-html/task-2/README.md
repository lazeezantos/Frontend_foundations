# Task 2 Documentation

## 1. Heading Outlines

### `index.html`
* `<h1>` Welcome message
  * `<h2>` What we offer
  * `<h2>` How to join
  * `<h2>` Plan your visit
  * `<h3>` services
  * `<h3>` Opening hour
  * `<h3>` Location and contact

### `about.html`
* `<h1>` About Our Library
  * `<h2>` Our Mission
  * `<h2>` Our Vision
  * `<h2>` Our History & Collections
  * `<h2>` What We Offer
  * `<h3>` Library by the Numbers *(Note: Consider changing to `<h2>` or placing under an `<h2>` to avoid skipping a heading level)*
  * `<h3>` Did You Know?


---

## 2. Semantic & Structural Elements Used (`about.html`)

* **`<article>` (Main container):** Used because the overview of the Science Museum Library is a self-contained, standalone piece of content that makes sense on its own.
* **`<section class="mission">`:** Used to thematically group the library's core mission statement under its own heading.
* **`<section class="vision">`:** Used to separate and organize the library's long-term vision statement as a distinct thematic block.
* **`<section class="history">`:** Used to group the background story and archival highlights of the library into a dedicated content section.
* **`<section class="services">`:** Used to organize the list of library services and facilities under a specific topic heading.
* **`<aside>`:** Used to hold supplementary highlights ("Library by the Numbers" and "Did You Know?") that are tangentially related to the main article rather than part of the primary narrative flow.
* **`<div>`:** None were used on `about.html`, as semantic HTML5 elements were sufficient to structure all content meaningfully.

---

## 3. Semantic vs. Presentational Inline Elements

* **`<strong>` vs. `<b>`:** `<strong>` indicates that text has strong importance, seriousness, or urgency (which screen readers may emphasize vocally), whereas `<b>` is purely stylistic and draws attention to text (like keywords or product names) without conveying extra semantic importance.
* **`<em>` vs. `<i>`:** `<em>` represents stress emphasis that changes the meaning or tone of a sentence, whereas `<i>` represents text in an alternate voice or mood—such as technical terms, foreign words, or ship names—without adding vocal emphasis.

---

## 4. How `<title>` and `<meta name="description">` Appear in Search Results

Search engines typically display the `<title>` tag as the **large, clickable blue headline** of a search result snippet, while the `<meta name="description">` content appears directly underneath it as the **short summary paragraph** describing the page's content to help users decide whether to click[span_1](start_span)[span_1](end_span).


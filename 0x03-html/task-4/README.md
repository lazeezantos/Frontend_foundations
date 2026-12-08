# Science Museum Library — Registration & Catalogue Search (`task-4`)

This project implements an accessible, semantically structured HTML5 registration form (`register.html`) and a catalogue search form for the **Science Museum Library** in Jimma. It utilizes built-in HTML5 constraint validation, ARIA attributes, and semantic grouping (`<fieldset>` and `<legend>`).

---

## 1. Form Validation Test Table

The table below documents test cases run against the HTML5 validation constraints defined in `register.html`:

| Field | Input Used | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| **Full name** (`#fullname`) | `Al` (2 characters) | Submission blocked; browser prompts that input must be at least 3 characters (`minlength="3"`). | Submission blocked with validation tooltip: *"Please lengthen this text to 3 characters or more."* |
| **Full name** (`#fullname`) | `Abebe Bikila` | Input accepted; meets `required` and `minlength="3"` / `maxlength="60"` rules. | Input accepted without errors. |
| **Email address** (`#email`) | `abebe.library.org` | Submission blocked; browser requires a valid email format containing `@` (`type="email"`). | Submission blocked with validation tooltip: *"Please include an '@' in the email address."* |
| **Date of birth** (`#birthdate`) | `2023-05-10` | Submission blocked; date exceeds `max="2020-12-31"`. | Submission blocked; browser states value must be `12/31/2020` or earlier. |
| **Username** (`#username`) | `user 1!` | Submission blocked; spaces and `!` violate `pattern="[A-Za-z0-9]{4,16}"`. | Submission blocked; browser displays *"Please match the requested format."* |
| **Username** (`#username`) | `JimmaReader01` | Input accepted; 13 alphanumeric characters match `[A-Za-z0-9]{4,16}`. | Input accepted without errors. |
| **Password** (`#password`) | `pass123` (7 chars) | Submission blocked; violates `minlength="8"`. | Submission blocked with validation tooltip requesting 8 or more characters. |
| **Membership type** (`name="membership"`) | *(None selected)* | Submission blocked; at least one radio button must be chosen (`required`). | Submission blocked; browser highlights radio group and asks to select one of these options. |
| **Main reason** (`#service`) | *(Default placeholder)* | Submission blocked; default `<option value="" disabled selected>` does not satisfy `required`. | Submission blocked; browser prompts user to select an item in the list. |
| **Books per visit** (`#books`) | `15` | Submission blocked; value exceeds `max="10"`. | Submission blocked; browser states value must be less than or equal to 10. |
| **Library rules** (`#agree`) | *(Unchecked)* | Submission blocked; checkbox has `required` attribute. | Submission blocked; browser prompts user to tick the box to proceed. |

---

## 2. Difference Between `GET` and `POST` (with Observed Query String)

Both HTTP methods are demonstrated in `register.html` across two separate forms:

* **`POST` (`<form action="/submit" method="post">` — Registration Form):**
  * **How it works:** Sends form data inside the **HTTP request body**, keeping sensitive user inputs (such as passwords, email addresses, and phone numbers) out of the URL and browser history.
  * **Use case:** Used when submitting sensitive data or creating/modifying records on a server (e.g., creating a new library account).
  * **Observed behavior:** Clicking **Submit registration** navigates to `/submit` with no form data appended to the URL bar.

* **`GET` (`<form action="catalogue.html" method="get">` — Catalogue Search Form):**
  * **How it works:** Appends form data directly to the target URL as URL-encoded name/value pairs (a query string). Because the parameters live in the URL, `GET` requests can be bookmarked, shared, or cached, but should never be used for sensitive data.
  * **Use case:** Used for retrieving or filtering data without altering server state (e.g., searching the library catalogue).
  * **Observed Query String:** Entering `Quantum Physics` into the search box (`name="q"`) and submitting redirects the browser to:
    ```text
    catalogue.html?q=Quantum+Physics
    ```

---

## 3. Difference Between `submit`, `reset`, and `button` Types

The `<button>` element accepts a `type` attribute that controls its default behavior inside a `<form>`:

1. **`type="submit"`** *(Used on "Submit registration" and "Search")*
   * Triggers HTML5 constraint validation on all form controls. If all required fields and patterns pass, it packages the form data and sends it to the URL defined in the form's `action` attribute using the specified `method` (`GET` or `POST`).
2. **`type="reset"`** *(Used on "Reset form")*
   * Immediately restores all form fields within its parent `<form>` back to their initial default values (clearing text inputs, unchecking checkboxes/radios, and resetting `<select>` dropdowns) without contacting a server.
3. **`type="button"`**
   * Has **no default browser behavior**—it neither submits nor clears the form. It is used solely as a clickable control for custom client-side JavaScript actions (such as toggling password visibility, calculating fees, or opening a modal). *(Note: Omitting the `type` attribute on a `<button>` inside a form defaults to `type="submit"`.)*

---

## 4. Why Browser Validation Alone Is Not Enough to Protect a Real Server

Client-side HTML5 validation (`required`, `minlength`, `pattern`, `type="email"`, `max`) improves user experience by catching mistakes immediately, but it provides **zero security** for a backend server:

* **Easy to Bypass in DevTools:** Any user can open browser Developer Tools (Inspect Element), remove `required` or `pattern` attributes, or change `<input type="number" max="10">` to accept arbitrary values before submitting.
* **Direct HTTP Requests:** Attackers do not need to use your HTML page at all; they can send forged `POST` requests directly to `/submit` using tools like `curl`, Postman, or automated scripts, bypassing the browser completely.
* **Malicious Payloads & Injection:** HTML attributes cannot sanitize input against security threats such as **SQL Injection**, **Cross-Site Scripting (XSS)**, or buffer overflows.
* **Data Integrity & Business Logic:** Only the server can verify rules that depend on database state—such as checking whether a `username` or `email` is already registered, hashing passwords securely before storage, or enforcing rate limits.

For these reasons, every real-world application must pair client-side validation with strict **server-side validation, sanitization, and authentication**.


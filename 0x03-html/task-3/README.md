# Task 3: Science Museum Library Schedule

## Table Data & Accessibility (`scope`)
* **Why the table is real tabular data:** The schedule organizes structured, multi-dimensional data where every cell represents a specific relationship between a day of the week (`Day`) and three corresponding attributes (`Event`, `Time`, and `Room`). Because this information relies on row-and-column intersections rather than visual layout, a `<table>` is the semantically appropriate element.
* **What `scope` tells a screen reader:** 
  * `scope="col"` on the `<thead>` headers (`Day`, `Event`, `Time`, `Room`) tells screen readers that each header applies to all cells vertically below it in that column.
  * `scope="row"` on the day cells (`Monday` through `Sunday`) tells screen readers that each day acts as the header for all cells horizontally across that row. When a user navigates to a cell like "Main Hall," the screen reader announces both its column and row context ("Tuesday, Room: Main Hall").

## Semantic Figures (`<figure>` & `<figcaption>`) vs. `<div>`
* **Explicit semantic association:** Wrapping an `<img>` and `<figcaption>` inside a `<figure>` programmatically links the caption to the image. A `<div>` with an `<img>` and a `<p>` creates a generic container with no structural relationship between the text and the graphic for assistive technologies or search engines.
* **Self-contained content:** `<figure>` tells browsers and screen readers that the image and its caption form a single, self-contained unit referenced by the main document, improving document outline clarity and accessibility.

## Video Fallback Behavior
* When a visitor's browser cannot play the `<video>` element or does not support the `video/mp4` format, it ignores the `<source>` tag and renders the fallback HTML nested inside `<video>`:
  > Your browser cannot play this video. [Download the library tour (MP4)](media/library-tour.mp4).
* *(Note: In your current HTML, the `<source>` points to `media/Quran.mp4` while the fallback download link points to `media/library-tour.mp4`—make sure both filenames match your actual video file.)*

## Media Credits & Sources
* **`images/Study_space.jpg`:** [Replace with creator name / source website, e.g., Photo by Jane Doe on Unsplash / Personal photo] — License: [e.g., Unsplash License / CC BY 4.0 / All rights reserved].
* **`images/Robotics_space.jpg`:** [Replace with creator name / source website] — License: [e.g., Pexels License / CC0].
* **`media/Quran.mp4` (or `media/library-tour.mp4`):** [Replace with creator name / source] — License: [e.g., Personal recording / CC BY 4.0].
* **`media/test.m4a`:** [Replace with creator name / source] — License: [e.g., Personal audio recording / CC BY 4.0].
* **Map Embed:** Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, licensed under the Open Data Commons Open Database License (ODbL).

## Why an `<iframe>` Source Must Be Trusted
* **Security risks:** An `<iframe>` embeds a live external webpage directly inside your site. If the source is untrusted or compromised, it can run malicious JavaScript, attempt phishing attacks, redirect users to harmful sites, or exploit cross-site scripting (XSS) vulnerabilities.
* **Privacy & reputation:** Untrusted third-party embeds can silently track visitors using cookies or fingerprinting, and any offensive or broken content displayed inside the frame reflects directly on the host website. Using a reputable, HTTPS-secured provider like OpenStreetMap ensures the embedded map is safe and reliable.


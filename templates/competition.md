---
# ─────────────────────────────────────────────────────────────────────────────
# BLUEPRINT for a competition page. This file is NOT published (it lives
# outside the content/ folder). To make a new page:
#   1. copy this file into content/competitions/
#   2. rename it, e.g. isc-27.md  ->  the page will be at /competitions/isc-27
#      (lowercase, words separated by "-", no spaces)
#   3. fill in the fields below and replace the text in the body
#   4. add the page to the menu in components/Navbar.vue (the "Competitions"
#      list, newest first) and to the footer in components/Footer.vue
# ─────────────────────────────────────────────────────────────────────────────
title: "Competition Name 27"              # big yellow title on the page
description: "One sentence about it."     # short summary (not shown on the page)
date: "2027-01-01"                        # shown at the top right; format YYYY-MM-DD
---

<!-- Opening paragraph: no heading above it. 2-4 sentences that say what the
     competition is, where and when it happened, and that PlumJuice took part. -->

Write the opening paragraph here. Text in **double stars** becomes bold, and a
link looks like [this](https://example.com).

<!-- Every "## Heading" appears in the table of contents on the left.
     "### Heading" appears there as a sub-item. Keep headings short. -->

## About the competition

What the competition is, who organises it, and what the teams have to do.

## The team

- **Name Surname**: role in the team
- **Name Surname**: role in the team
- **Name Surname**: role in the team

## Our experience

How it went, what you built, what you learned.

<!-- A picture with a caption. Use an image that is already online (the other
     articles use Cloudinary links) and paste its address in src="...". -->
<figure>
    <img src="https://res.cloudinary.com/your-image-link.jpg" alt="Short description of the picture">
    <figcaption>Caption shown under the picture</figcaption>
</figure>

### A smaller sub-section

Optional: use ### for a sub-section inside a section.

## Results

> Optional highlighted box: a result, a ranking or a quote.

## What's next

What the team plans for the next edition.

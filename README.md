# HTML Newspaper Recreation - The Daily Newspaper (London, 1986)

## Student Information
- **Name:** Muhammad Yamman
- **Roll Number:** 22P-3000
- **Section:** BCS-8A

## Original Newspaper
- **Name:** The Daily Newspaper (London Edition) — covering Pakistani events of October 1986
- **Date:** Tuesday, October 21, 1986
- **Source:** Personal archive / historical newspaper collection

## Project Description
This project recreates the front page of a pre-1990 newspaper edition from October 21, 1986, covering two major sporting events: Pakistan's 11th-place finish at the 1986 Men's Hockey World Cup in London, and West Indies' victory over Pakistan in the opening ODI of their 5-match series in Peshawar. The layout closely mirrors a classic multi-column broadsheet format using only HTML tables and inline styles. A PIA flight schedule advertisement is also included in the lower section, faithful to the original newspaper's commercial content.

## Features Implemented
- Multi-column table-based newspaper layout (4 columns: far-left, center, sidebar, right)
- Semantic HTML5 tags: `<header>`, `<nav>`, `<article>`, `<section>`, `<footer>`
- Proper heading hierarchy using `<h1>` through `<h4>`
- At least 3 images with descriptive `alt` attributes (hockey action photos, World Cup logo, cricket match photo)
- Full PIA flight schedule rendered using nested HTML `<table>` elements
- Inline styles only — no external CSS files or JavaScript
- HTML comments on every major section explaining its purpose
- Consistent 2-space indentation throughout
- Pull-quote/callout box using a bordered table
- Beige background (`#E8DCC8`) to simulate vintage newsprint aesthetic

## Challenges Faced
The most difficult part was replicating the multi-column newspaper layout using only HTML tables without any CSS grid or flexbox — achieving consistent column heights and proper nesting required careful use of `valign`, `width` percentages, and `min-height` attributes. Translating the complex PIA flight schedule into a readable HTML table while keeping it visually accurate to the original advertisement was also time-consuming but solved by using `colspan`, `bgcolor`, and careful cell alignment.

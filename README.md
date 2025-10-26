# The Weekly Wallet Blog

This repository contains the static HTML and CSS files for The Weekly Wallet, a witty and stylish companion blog for the main `cataloguethisweek.com` website. The site is designed to be lightweight, fast, SEO-friendly, and fully responsive, built entirely without JavaScript.

## Project Overview

The blog's purpose is to make saving money fun. It provides humorous and witty tips for shoppers, showing them how to master the weekly flyers and get the best deals without taking life too seriously. It supports the main `cataloguethisweek.com` platform by driving organic traffic through engaging, shareable content.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** Spanish
*   **Theme:** Retro / Vintage (Using a classic palette of off-white cream, dark brown, and muted teals and golds)
*   **Font:** Playfair Display (A stylish serif font from Google Fonts for headings)
*   **Tone of Voice:** Humorous & Witty

This results in a blog with a unique, old-school charm that feels like reading a clever magazine from a bygone era, making the topic of grocery savings entertaining.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the retro theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid to adapt to all screen sizes.
*   **Dependencies:** The only external resource is the "Playfair Display" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Lists recent articles
├── offers.html                 # Offers landing page by country
├── about.html                  # About Us page
├── contact.html                # Contact page
├── styles.css                  # All CSS styles for the website
├── article-meijer-us.html      # Article for Meijer (US)
├── article-spar-za.html        # Article for SPAR (South Africa)
├── article-asda-uk.html        # Article for ASDA (UK)
├── article-penny-de.html       # Article for PENNY (Germany)
├── article-sobeys-ca.html      # Article for Sobeys (Canada)
├── article-iga-au.html         # Article for IGA (Australia)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding new content is straightforward. Follow these steps:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-store.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-meijer-us.html`) and paste it into your new file. This ensures the structure and styling are consistent.
3.  **Update Head Content:** In the `<head>` section of the new file, update the `<title>` and `<meta>` description/keywords tags in Spanish to reflect the new article's topic.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word article in Spanish, maintaining the humorous and witty tone.
6.  **Update Sidebars:** Update the "Related Articles" list in your new article's sidebar. It is also best practice to add a link to your new article in the sidebars of the *other* existing articles to improve internal linking.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Latest Articles" section. Update the link, title, and excerpt to point to your new article file.

# webdev-capstone
# Foodie: Online Food Delivery Landing Page

A responsive, single-page front end for a food delivery service, built with HTML and CSS only.

## Features

- **Sticky header** with navigation links and an "Order Now" button
- **Hero section** with a background image and fade-in animation
- **Search bar** with fields for delivery location and food or restaurant
- **Categories:** Pizza, Burgers, Sushi, Indian, Chinese and Desserts
- **Featured restaurants:** six cards with image, cuisine, rating and starting price (₹)
- **Special offers:** first-order discount, free delivery above ₹299 and Friday Buy 1 Get 1
- **Customer reviews:** three testimonial cards
- **Contact form** with name, email, subject and message fields
- **Footer** with quick links

## Tech Stack

- HTML5
- CSS3 (Grid, Flexbox, custom properties, media queries, keyframe animation)
- [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts
- Images from [Unsplash](https://unsplash.com)

## Getting Started

No build step or dependencies are needed.

1. Save the page as `index.html`.
2. Open it in a web browser.

An internet connection is required to load the font and images.

## Project Structure

```
.
├── index.html    # Markup and embedded styles
└── README.md
```

## Responsive Layout

| Screen width | Category columns | Restaurant columns | Offer and review columns |
|---|---|---|---|
| Above 1024px | 6 | 3 | 3 |
| 769px to 1024px | 3 | 2 | 3 |
| 768px and below | 2 | 1 | 1 |

At 768px and below, the navigation and search bar also stack vertically. At 480px and below, the hero and headings become smaller.

## Customization

Change the theme colors in the `:root` block:

```css
:root {
    --primary: #f04444;
    --dark: #252525;
    --light: #fff5f3;
    --white: #ffffff;
}
```

Some colors, such as the button hover color and footer background, are set directly in their own rules.

To add a restaurant, copy an `<article class="restaurant-card">` block inside `.restaurant-grid` and edit its content.

## Current Limitations

This is a static front end with no JavaScript or backend.

- The search bar does not filter results. The "Search" button only scrolls to the restaurant section.
- "Order Now" only scrolls to the restaurant section. There is no cart or checkout.
- Category and restaurant cards are not clickable.
- The contact form checks required fields in the browser, but does not send or store messages.
- Restaurants, ratings, offers and reviews are hard-coded.

## Possible Improvements

- Add search and category filtering with JavaScript
- Add menus, a cart and checkout
- Connect the contact form to a backend or form service, adding a `name` attribute to each field
- Add a link to the reviews section in the navigation

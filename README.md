# Greenden — Plants & Home Decor

Greenden is a plant-inspired website concept created for people who enjoy bringing nature into their living spaces. The website presents a collection of decorative plants and flowers, highlights popular products, and gives visitors a simple way to explore the brand and get in touch.

## About the Project

Greenden focuses on indoor plants and plant-based home decor. Its clean, green-themed design is intended to create a calm, nature-inspired browsing experience.

## Features

- **Home page:** Introduces Greenden and its indoor plant collection.
- **About section:** Highlights the store's assortment, shipping, and customer-support themes.
- **Best sellers:** Showcases featured plants and decorative plant collections.
- **Customer reviews:** Displays sample customer feedback.
- **Newsletter section:** Provides a subscription interface in the page design.
- **Contact page:** Includes fields for visitors to enter their email, subject, and message.
- **Responsive layout:** Uses Tailwind CSS utility classes to adapt the layout to different screen sizes.

## Technologies Used

- HTML5
- Tailwind CSS 2.2.19 (loaded through the CDN)
- SVG icons

## Project Structure

The following files are included in this repository:

```text
Greenden/
├── index.html
├── prodect.html
├── contect.html
├── README.md
└── image/
    ├── logo.jpeg
    └── plant image assets
```

The home page also links to `prodect.html`. Add that page to the project if it is part of your website. Keep the `image` folder and its referenced image files in the same relative locations so that images and the favicon load correctly.

## Getting Started

No build tools or package installation are required.

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code or another editor.
3. Make sure the `image` folder and all referenced image files are present.
4. Open `index.html` in your browser.

You can also use the **Live Server** extension in Visual Studio Code to preview the website while editing.

## Customization

- Update the plant names, descriptions, and displayed prices in `index.html`.
- Replace the sample plant images with your own images while keeping the file paths in sync.
- Edit the contact-page content in `contect.html`.
- Customize the design by changing the Tailwind CSS utility classes.

## Current Scope

This repository contains a static front-end website. The contact form and newsletter area are currently presented as interface elements; no form-submission, newsletter service, shopping cart, or payment backend is configured in the supplied files.

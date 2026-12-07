# Wanderlust Travel Agency: Bootstrap Components Checkpoint

A responsive landing page for a travel agency, built with **HTML**, **CSS** and **Bootstrap 5** as part of my GoMyCode checkpoint. 

## Features

- **Navbar:** fixed at the top, with the agency name on the left, navigation links on the right, and a hamburger menu on small screens.
- **Hero section:** full-screen background image with a heading, a subheading and a call-to-action button.
- **Destinations:** a responsive grid of Bootstrap cards (Nairobi, Mombasa and Kisumu), each with an image, a title, a description and a "Learn More" button.
- **Tours:** a Bootstrap accordion showcasing tour packages, with duration badges and "View Details" links.
- **Contact form:** Bootstrap form components with fields for name, email, destination of interest and a message, plus built-in browser validation.
- **Footer:** social media icons (Bootstrap Icons) and copyright information.
- **Custom theme:** a teal and sand colour palette defined with CSS variables.

## Technologies Used

- HTML5
- CSS3 (custom styles and CSS variables)
- [Bootstrap 5.3](https://getbootstrap.com/) (grid system, navbar, cards, accordion, forms, badges)
- [Bootstrap Icons](https://icons.getbootstrap.com/)

## Project Structure

```
Bootstrap-components-checkpoint/
├── css/
│   └── style.css
├── images/
│   ├── hero.png
│   ├── Nairobi.png
│   ├── Mombasa.png
│   └── Kisumu.png
├── index.html
└── README.md
```

## Responsive Design

The layout adapts to different screen sizes using Bootstrap's grid classes:

| Screen size | Destination cards per row |
|-------------|---------------------------|
| Phone       | 1                         |
| Tablet      | 2                         |
| Laptop+     | 3                         |

The page was tested on a real phone as well as in the browser's device toolbar.

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/abdirahmannur-dev/GomyCode-Bootstrap-components-checkpoint.git
   ```
2. Open the project folder.
3. Open `index.html` in your browser (or use the **Live Server** extension in VS Code).

No installation is needed. Bootstrap is loaded from a CDN, so an internet connection is required.

## What I Learned

- Building responsive layouts with Bootstrap's 12-column grid (`container`, `row`, `col-md-6`, `col-lg-4`)
- Using Bootstrap components: navbar, cards, accordion, forms and badges
- Customizing Bootstrap with my own CSS and variables
- Linking files correctly (for example, `../images/hero.png` from inside the `css` folder)
- Testing responsiveness across screen sizes

## Notes

- The contact form is a front-end design only. It does not send messages yet.
- Some links use `#` as a placeholder until real pages are available.

## Author

**Abdirahman Nur**
GoMyCode Checkpoint: Bootstrap Components
